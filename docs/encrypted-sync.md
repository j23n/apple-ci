# Encrypted sync

How j23n's apps keep a person's devices in step through storage that can't read anything. Every device has a full copy and works offline. The store (iCloud) holds only sealed objects with random or numbered names. Edits merge with [Automerge](https://automerge.org).

This is format 1. j23n/people implemented it first, and caniretireyet follows it. An app that syncs follows this document. Where an app differs, its own docs say how and why. Nobody outside has reviewed this design yet. Someone should before anyone but its author relies on it.

## What it protects

| Someone with | Can learn or do |
| --- | --- |
| The store: the iCloud account, or Apple | How many devices and objects there are, how big they are within a padding bucket, and when they were written. They can delete objects or hold new ones back, which stops sync, and the devices say so. They can't read anything, and devices refuse anything they change, add, move or replay. |
| A recording of the store and a future quantum computer | The same. The key exchange and the signatures are post-quantum, and the ciphers use 256-bit keys. |
| The store and the recovery code | Everything |
| An unlocked device in the vault | Everything on it, and everything written while it stays in the vault. It can add and remove devices, or close the vault. It can't change the recovery code, so the person can always take the vault back with it. |
| A device that was removed | What it already had. It can't read anything sealed after its removal, and nothing it writes after its removal counts. |
| The pairing code, seen while it's offered | Nothing, unless they can also write to the store. Then their device could ask to join in place of the person's, and the person would see a confirmation number that doesn't match ("Adding a device"). |

## Overview

```mermaid
flowchart LR
  subgraph Device
    E[Entities, one Automerge document each] --> O[Outbox]
  end
  O -->|sealed and signed| L[This device's log]
  L --- S[(Store)]
  K[Keyring versions] --- S
  P[Snapshots] --- S
  M[Read markers] --- S
```

- Everything the person edits is a set of **entities**. Each entity is one Automerge document.
- Each device writes its edits to **its own log**, numbered from 1. No other device writes those names.
- A **snapshot** holds every entity, so a new device starts from it and old logs can be deleted.
- Each device's **read marker** says how far it has read every log and which keyring version it follows, so nothing is deleted before everyone has it.
- The **keyring** lists the devices and holds the vault key, sealed to each device. Each version is signed by a device of the version before.

## Data model

### Entities

An entity is one Automerge document. It is the unit that merges, that's deleted, and that can be erased.

- **IDs** are `<kind>:<name>`. The kind is a lowercase word the app defines, such as `person`, `note` or `month`. The name is either a lowercase UUID, for things the person creates, or derived from a natural key, such as `month:2026-12`, so that two devices that create the same thing offline edit the same document. IDs use lowercase letters, digits and `-_/.:`.
- **Granularity is the app's choice.** people keeps one entity per person, note, reminder and link. caniretireyet keeps one entity per library file, such as a month of history. A smaller entity merges better and can be erased on its own. A bigger one costs less per record.
- **The app's own files or tables are a projection.** The entities are the truth for everything that syncs. The app rebuilds its projection from them and never edits the projection on its own.

### Inside a document

- **Fields** sit in the root map. Their names are part of the format: never rename one, and keep fields you don't know about.
- **Values** are strings, numbers (Automerge's `F64`) or booleans. Anything that must stay exact, such as money and dates in caniretireyet, is a string in the same form as the app's files.
- **Text that two devices may edit at once**, such as a note, is an Automerge `Text` object, changed with `updateText`, so the edits merge word by word. Everything else is replaced whole.
- **Keyed records inside one document** are a map from the record's key to the record, never a list. Two devices adding the same record then share one map entry instead of adding a duplicate. Use a list only where the person chose the order.
- **Nested maps made on two devices at once don't merge.** When two devices put a new map under the same key, one map wins whole and the other's fields are hidden. Avoid it with IDs derived from natural keys (root fields merge one by one), by flattening keys (`contacts.name`, `tag.family`), or with a genesis change. Where it can still happen, as for one record added on two devices at once, the app shows it to the person like any other conflict.
- **Genesis changes.** Containers that every copy of a document needs, such as a month's record maps, are made by a genesis change that every device builds byte for byte the same: the actor is the first 16 bytes of `SHA-256("j23n-sync/1/genesis/<kind>/<n>")`, the timestamp 0, no message, and the same operations in the same order. Every device then makes the change with the same hash, and they all share the same containers. A genesis change never changes. A kind that needs different containers gets genesis `n + 1`, with its own actor. Each app tests the hash of each genesis change against a fixed value.
- **Actors.** For its own edits, a device's Automerge actor is the UTF-8 bytes of its device ID. Only one process writes with it: the app. An extension that changes data hands the change to the app. An actor never makes two different changes with the same sequence number: "Starting over as a new device" and the rules for deleting below keep it that way.
- **Who wrote a change** comes from the change's actor and timestamp. It's for display only. It isn't authenticated, and clocks can be wrong.

### Conflicts

Automerge picks the same value on every device without asking anyone.

- Edits to different fields both count.
- Edits to the same `Text` merge.
- Edits to the same field at the same time: every device shows the same value. When the field matters to the person, the app offers the other value too (`getAll`).
- Something that only the person can decide, such as one phone number linked to two people, goes on a list for them.

### Deleting

A deleted entity gets a **tombstone**: `{id, heads, deletedAt, device}`, where `heads` are the document's heads that the person saw when they deleted it.

- The entity is dead while some tombstone holds every one of the document's current heads.
- An edit made on another device without knowing about the deletion adds a head outside the tombstone, so the entity comes back, with a note that it was deleted on one device and edited on another. Keeping it sets the field `acknowledged.<tombstone id>` to true. Deleting it again adds another tombstone.
- **A device never edits a dead entity.** Bringing something back makes a copy under a new ID. Another device may already have erased the original, and could never apply an edit that builds on history it no longer has.
- An app may skip tombstones and mark deletion with a field instead, as caniretireyet does for deleted files. Then a deletion and an edit made on two devices at once merge like any two edits, and nothing is erased below the document.

### Erasing

Only entities with a random UUID in their ID are erased. An entity with a derived ID could be made again later under the same ID, and its new changes would clash with the old ones on a device that hadn't erased it yet. Its deletion keeps the document.

A device erases a dead entity once every current device has read the log that carried its tombstone, and this device has read every log that the others had written by the time they said so. Then no edit made without knowing about the deletion can still arrive. Erasing removes the document, its tombstones and everything kept about it. The next snapshot leaves it out, and logs that held it are deleted once a snapshot covers them.

- A live document keeps the history of every value it ever held. Something that must be erasable on its own is its own entity.
- A device that hasn't synced for a long time holds up erasing, the deletion of old logs and keyring finality. After 90 days without a read marker from a device, the app asks whether to remove it.

### What doesn't sync

- Anything the app can fetch or work out again, such as prices or caches.
- Large data that only one device writes, such as people's imported message history, goes in an **app stream** instead ("App streams").

## Keys

No cryptography is written here. Everything comes from Apple's CryptoKit, or [swift-crypto](https://github.com/apple/swift-crypto) on Linux. How the pieces fit together is ours, and is what a reviewer should look at.

| Key | What it is | Where it lives |
| --- | --- | --- |
| Vault key | 32 random bytes. A new one replaces it whenever a keyring version removes a device, changes the recovery code, or applies a change again after a fork. Its key ID is the first 8 bytes of `HKDF-SHA256(vault key, salt: vault ID, info: "j23n-sync/1/key-id")`. | In the keyring, sealed to each device and to the recovery key. Earlier vault keys are sealed under the current one. |
| Object key | 32 random bytes per object, for AES-256-GCM. Wrapped with AES-KW (RFC 3394) under `HKDF-SHA256(vault key, salt: vault ID, info: "j23n-sync/1/wrap")`. | In the object's header |
| Device keys | X-Wing (ML-KEM-768 with X25519) for receiving the vault key with HPKE, and ML-DSA-65 and P-256 for signing. A signature counts only if both verify, so a forger has to break both. | Signing keys in the Secure Enclave where there is one. The X-Wing seed and any software signing key in the Keychain, `AfterFirstUnlockThisDeviceOnly`, not synchronized. |
| Recovery key | The same three kinds of key, derived from the recovery code: `HKDF-SHA256(code, salt: app ID, info: "j23n-sync/1/recovery/<part>")`, where the part is `x-wing`, `ml-dsa`, or `p256/<attempt>` with attempts from 0 until the bytes make a valid P-256 key. | Nowhere. The person keeps the code. |
| Pairing key | `HKDF-SHA256(code, salt: app ID, info: "j23n-sync/1/pair/<purpose>")` | Nowhere. The code lives ten minutes. |
| Local key | Encrypts the device's own copy, where the app encrypts it itself (people's SQLCipher database) | Keychain, like the device keys |

HPKE uses the ciphersuite `XWingMLKEM768X25519_SHA256_AES_GCM_256`, with info `"j23n-sync/1/vault-key"` and the authenticated data `<vault ID>|<recipient>|<key ID in hex>`.

**Codes.** Both codes use the 32 characters `ABCDEFGHJKLMNPQRSTUVWXYZ23456789`, which are hard to mistake for each other. Spaces and dashes are ignored and lowercase is accepted. A code goes into HKDF as its characters, uppercase, without spaces, in UTF-8.

- The **recovery code** is 30 random characters (150 bits) and 2 check characters, the first two bytes of `SHA-256("j23n-sync/1/recovery-check/" + the 30)`, each mod 32. All 32 characters go into HKDF. It's shown as eight groups of four.
- The **pairing code** is 20 random characters (100 bits), shown as five groups of four and as a QR code holding `j23n-pair:<app ID>:<the 20>`. It works once, for ten minutes.

## Sealed objects

Every object except `keys/` and `pair/` is sealed in the same way.

1. **Encode** the value as a binary property list ("Encodings"). Compress it with zlib: 4 bytes of original size, big-endian, then a zlib stream (RFC 1950, as `compress2` writes it, not the raw DEFLATE of Apple's Compression framework). A reader refuses more than 256 MB.
2. **Sign** it. The envelope is `{signer, keyring, signatures, body}`: the signer's device ID, the ID of the keyring version it follows, the two signatures and the compressed body. Both signatures cover `"j23n-sync/1/object\0" + name + "\0" + keyring (32 bytes) + body`.
3. **Pad** the encoded envelope. The padded plaintext is its length (4 bytes, big-endian), the envelope, then zeros: up to 4 KiB in all, or above that up to the next multiple of 2^(⌊log2 n⌋ − 3) bytes, where n is the length before padding. That adds at most 12.5%.
4. **Encrypt** it with a new object key:

```
"JSY1"            4 bytes   magic and sealing format
key ID            8 bytes   which vault key wraps the object key
wrapped key      40 bytes   AES-KW of the object key
nonce            12 bytes ┐
ciphertext        n bytes ├ AES-256-GCM, authenticating the 52 header bytes + the object's name
tag              16 bytes ┘
```

The name is authenticated twice, by the cipher and by the signatures, so an object moved to another name doesn't open. A value that was signed is carried as its bytes and never encoded again, so the encoder doesn't need to be deterministic. Unknown fields in a decoded value are ignored.

Per-object keys mean no AES-GCM nonce is ever used twice under one key, however many objects there are.

The keyring's `details` and `earlier` keys are sealed with step 4 alone: no envelope, no padding.

## The keyring

The keyring says who is in the vault. It's stored in plain view, signed, because a new device must be able to check it before it has any key.

```
Signed  { payload: bytes, signer, signatures, recoveryProof? }
          signatures over "j23n-sync/1/keyring\0" + payload
Payload { format, app, vault, version, parent, createdAt, closed?,
          devices: [{id, keys, addedAt}],
          removed: [{id, keys, lastLog}],
          recovery: public keys,
          roles: {role: device ID},
          keyID, vaultKeys: [{recipient, key}],
          earlier: [{keyID, key}],
          details: sealed {device ID: {name, kind}} }
```

- A version's **ID** is the SHA-256 of its payload bytes. Objects with the same payload are the same version, whatever their wrapping, so the store can't make a new version by re-encoding the wrapper or altering an ECDSA signature.
- A version is stored as `keys/<version>/<ID in lowercase hex>`. A device ignores an object whose payload doesn't hash to the ID in its name.
- `format` is the protocol version ("Format versions"). `app` is the app's bundle ID. `vault` is a lowercase UUID, made once.
- `parent` is the parent version's ID, empty in version 1.
- `vaultKeys` holds the current vault key sealed to each device and to `recovery`. `earlier` holds every older vault key the signer knows of, losing siblings' included, sealed under the current one with the name `earlier/<key ID in hex>`.
- `details` holds the devices' names, sealed under the name `details/<version>`, because the store has no need for them.
- `roles` names the device that writes an app stream, such as people's `importer`.
- `recoveryProof` is a signature by the recovery key named in the payload. It's on version 1 and on every version that changes `recovery`, so a recovery code can tell the real vault from one the store made up.
- `closed` is set on the last version of a vault that was replaced ("Losing the recovery code").

### Checking a version

A version C is a valid child of version P when:

1. `C.vault` and `C.app` are P's, `C.format` is P's or higher, `C.version` is `P.version + 1`, `C.parent` is P's ID, and P isn't closed.
2. Its signer is a device in `P.devices` or `recovery`, and both signatures verify with that signer's keys in P.
3. `C.removed` contains `P.removed`, and no ID in `C.removed` is in `C.devices`. Device IDs are unique lowercase UUIDs.
4. A device that C removes has no role in C.
5. If C removes a device or changes `recovery`, its key ID is new.
6. If C changes `recovery`, it is signed by `recovery` (P's), and its `recoveryProof` verifies with the new recovery key.

A version that fails is ignored and shown as a problem.

### Forks

Two devices can change the keyring at once, and some stores can't refuse to create a name that exists. So a version can have more than one valid child. Every device picks the same one, by these rules in order:

1. A child signed by `recovery` wins over children signed by a device.
2. A child whose signer another child removes is out. A device that's being removed can't undo its removal with a child of its own. If this leaves no child, the children removed each other's signers: no device follows any of them, sync stops, and the app asks the person to settle it with the recovery code, which writes a child of the same parent that wins by rule 1.
3. Of the children left, the one with the lowest ID wins.

A version counts only when it and every version before it won.

**Finality.** A version is final once every device it lists has written a read marker naming it or a later version on its chain. A device never leaves a final version. A child of a final version's parent that turns up later, other than the final version, is ignored and shown as a problem: some device wrote it late, or the store held it back. So a stolen device can't undo its removal later, and a late sibling can't undo a recovery.

**After losing.** A device whose version lost writes its change again on top of the winner, with a new vault key, and puts its losing version's key in `earlier`. It never reuses the losing key, because the winner may have removed a device that the losing version still sealed it to. Devices keep the vault keys of losing versions that they can open, for reading the objects sealed with them.

A device that the winner removes, but that could open a losing sibling's key, may read what was sealed with that key until the change is written again. A fork lasts about as long as one sync, so this is a short window.

### Two vaults

If two devices set up a vault at the same time, there are two versions 1, of different vaults. A device that just set one up lists `keys/` again a minute later. If another valid version 1 for the same app exists, the one with the lowest ID wins. The loser's device throws its vault away, tells the person that the recovery code it showed is void, and joins the winner by pairing. A device that already follows a vault never switches to another one, so this can't be used to move devices away later.

## Objects in the store

| Name | Holds | Counts only when signed by |
| --- | --- | --- |
| `keys/<version>/<ID>` | A keyring version | See "Checking a version" |
| `log/<device>/<n>` | Edits made on one device, numbered from 1 with no gaps | That device, while it's current. Once it's removed, its logs aren't read any more ("Removing a device"). |
| `snap/<random>` | Every entity at one point | A current device |
| `seen/<device>/<n>` | How far that device has read | That device, while it's current |
| `pair/<place>/request`, `pair/<place>/reply` | The two messages that add a device | Nobody: they're protected with the pairing code |
| `<stream>/<random>`, `<stream>-index/<n>` | An app stream, such as people's `hist/` and `index/` | The device the stream's role names |

- An object is never changed, only created or deleted.
- Names use lowercase letters, digits, `-` and `/`, never `.`, because the CloudKit store turns `/` into `.`. A name that doesn't fit is ignored, iCloud Drive's conflict copies among them. `<random>` is a lowercase UUID.
- An object that opens but fails its check, or is sealed under a key the device doesn't have, isn't applied, and the device shows that sync has a problem. A log that can't be applied stops that device's log there, because later logs build on it.
- An envelope or read marker that names a keyring version the device can't find means the store is holding the keyring back, or showing devices different forks. The device stops writing and says so.

### Bodies

```
Log      { after: {device: n}, operations: [{entity, changes?, tombstone?}] }
Snapshot { covers: {device: n}, at, entities: [{entity, document, tombstones, arrivals}] }
Seen     { applied: {device: n}, keyring, at, formats: [n], app? }
```

- `after` is how far the writer had read every other device's log when it wrote this one; it leaves out the writer. A reader applies log `n` of a device only after its log `n − 1`, and after it has read every other log as far as `after` says, but no further than a removed device's `lastLog`. That way a tombstone never arrives before the edits it names. A reader that can't go on, because a log it needs is gone or belongs to a removed device, applies the snapshots.
- `changes` are the bytes of Automerge's `encodeChangesSince` since the last log, or of `save()` after a device sends everything again. Applying the same changes twice changes nothing.
- A snapshot's `covers` is how far its writer had read every log, its own included. A device that applies it treats those logs as read. `document` is Automerge's `save()`. `arrivals` says, for each tombstone, which log carried it (`{device, number}`), so erasing can tell when everyone has it.
- A read marker's `applied` includes the writer's own latest log number. `keyring` is the ID of the version the writer follows. `app` is for an app's own needs, such as the index people's history has reached.

## Syncing

A sync is one pass through these steps. Each step records what it did in the device's own database before the next, so stopping anywhere loses nothing. Objects waiting to go up sit in an outbox, written in the same transaction as the change that made them.

1. **Keyring.** List `keys/`, check new versions, and follow the winners. If this device isn't in the version it follows, it was removed: it stops and says so. If the newest version is older than one this device already has, or the version it follows is gone, the store went backwards: it stops and says so.
2. **Went back?** The device works out the highest log number of its own that exists anywhere: its own logs in the store that open and verify as signed by it, the `applied` of every read marker, its own included, and the `covers` of every snapshot. If that's higher than the last log its database knows, the database went back, for example to a backup. The device starts over ("Starting over as a new device").
3. **Upload** the outbox. When the store says an object already exists, the device reads it back. If it opens, verifies as its own, and holds the same body, it was sent just before the app stopped. Otherwise the store holds something else under that name: the device stops and says so.
4. **Snapshots**, on a device that has read nothing yet, or when a log it needs is gone: apply every snapshot from a current device.
5. **Logs.** Apply other devices' logs in order, as "Bodies" says.
6. **Removed devices.** If this device read more of a removed device's log than its `lastLog`, it puts every entity in its outbox and sets that device back to `lastLog`. What it had read reaches the others as its own edits.
7. **Write a log** from the outbox, in parts of about 1 MB.
8. **App streams.**
9. **Read marker.** Write `seen/<this device>/<n>` when what it has read or the keyring version it follows changed, then delete its older markers.
10. **Clean up.** Erase entities as "Erasing" says. Write a snapshot when 64 logs aren't covered by one, when this device first saw the newest snapshot 30 days ago and something isn't covered, or after erasing. Read it back before deleting older snapshots that it covers. Delete logs that the newest snapshot covers and that every current device has read, every log of a removed device once the newest snapshot covers its `lastLog`, and removed devices' read markers.

The newest snapshot is the one whose `covers` adds up to the most, then the one with the lowest name.

The store's listing may be incomplete for a while, as iCloud Drive's is on a new device. A step that finds less than it expects tries again on the next sync, unless it found something older than what the device already has.

### Starting over as a new device

A device whose database went back may have made edits since then with Automerge change numbers it had already used, so it can't go on under its own ID.

1. It notes the current values of every entity it changed since its last log, and throws its documents away.
2. It reads everything again: the snapshots, then every log, its own old ones included, which verify under its keys.
3. If it is still in the vault, it writes a keyring version, signed with its old keys, that removes its old ID with `lastLog` set to the highest of its own logs, and adds it under a new device ID with new keys. Otherwise it pairs again.
4. It writes the values from step 1 again as edits under its new ID, puts every entity in its outbox, and writes a snapshot.

A device that joins a vault again after being removed also takes a new device ID, and with it a new actor. While sync is on, an app keeps its sync state out of backups (`isExcludedFromBackup`), so a restored device usually has no state and simply joins again.

## Adding a device

1. A device in the vault (the **offering device**) shows a pairing code.
2. The new device makes its keys and a new device ID. It writes `pair/<place>/request`: its ID, public keys, name and kind, sealed with AES-256-GCM under the pairing key `request`, authenticating the name. `place` is the first 16 bytes, in lowercase hex, of the pairing key `place`.
3. The offering device opens the request and checks that the device ID is a lowercase UUID that isn't in `devices` or `removed`. If it sees more than one request at that place, it refuses them all and the person starts again.
4. Both devices show a **confirmation number**: six digits, the first 4 bytes of `SHA-256("j23n-sync/1/pair/confirm" + the sealed request)` as a big-endian number, mod 1,000,000. The person checks that they match and approves the device by its name, with Touch ID or Face ID.
5. The offering device writes a keyring version that adds the device. Then it writes `pair/<place>/reply`, sealed under the pairing key `reply`, holding that version's number and ID and the new device's public keys. It deletes the request.
6. The new device checks that the reply names its own keys, then fetches the version with that ID. It trusts that version and its parent. If a sibling wins instead, it follows the winner and waits for a version that lists it, which the offering device writes when it applies its change again. Then it deletes the reply and syncs.

The code never goes through the store. With 100 bits, the store can't work out the code from the place name within the ten minutes. Someone who works it out later finds public keys and a device name.

Someone who has seen the code and can also write to the store could put in their own request. If the person's own device's request is also there, the offering device refuses both. If they replace it, the confirmation numbers differ, unless they generate keys until the number matches: a million tries on average, which takes minutes. So comparing the numbers stops a casual attacker, not a determined one with access to the store ("Open questions").

## Removing a device

1. The removing device syncs first, to read as much as it can of what the other device wrote.
2. It writes a keyring version that moves the device to `removed`, with `lastLog` set to the last of its logs that this device has read, and a new vault key.
3. It writes a new snapshot. Its `covers` includes the removed device's logs up to `lastLog`, so the other devices get those edits from it, and snapshots from the removed device no longer count.

From then on, no device reads the removed device's logs. On a store that can't refuse to overwrite a name, a removed device could otherwise replace its own old logs that some device hadn't read yet. A device that had read more of them than `lastLog` passes on what it read as its own edits ("Syncing", step 6).

Everything written after the removal uses the new vault key, which the removed device never gets. Older objects stay readable to it, because it had a copy of them anyway.

## Recovery

When every device is lost, the recovery code opens the vault.

1. Derive the recovery keys from the code.
2. Find the newest version whose `recovery` matches those keys and whose `recoveryProof` verifies. That version is the anchor: the store can't make one up, and through `parent` it vouches for every version before it. Check that it won, then follow the winning chain from it to the newest version, checking each one. If the anchor lost to a sibling, or a later winning version changed `recovery`, this code doesn't open the vault.
3. Open the vault key sealed to `recovery`, and with it the earlier keys.
4. Make a new device and read everything: the snapshots and every log.
5. Write a version signed by `recovery`, on top of the newest version, that adds the new device. The person picks which old devices to remove, by default all of them, since recovering means they're lost. Each removed device's `lastLog` is the last of its logs that step 4 read.
6. Write a snapshot.

**Changing the code.** The person enters the current code on a device. The device writes a version signed by `recovery` with the new recovery keys, a `recoveryProof` by them, and a new vault key. It keeps the new recovery keys in the Keychain until that version is final, in case it has to write it again, then deletes them. The old code then opens only what was written before.

Needing the current code means a stolen device can't lock the person out. Until the change is final, someone else holding the old code could still race it with a recovery of their own, so check the list of devices afterwards.

**Losing the recovery code.** A lost code can't be replaced in the same vault. A device starts a new vault from its own copy instead: it writes a keyring version with `closed` set, sets up a new vault under a new device ID with a new recovery code, and deletes the old vault's objects. The other devices see that their vault closed and join the new one by pairing.

## App streams

An app stream holds large data that one device writes and the others only read, such as people's imported message history. It's an app's own extension.

- The keyring's `roles` names the device that writes it. Objects of the stream count only when that device signed them. Another device takes over by writing a version that changes the role. Removing the device clears its role.
- Data goes in packs, `<stream>/<random>`, of up to about 4 MB. An index, `<stream>-index/<n>`, lists the current packs, so a device can load the newest first. Index numbers only go up.
- Only the writing device deletes packs and indexes from the store. Readers drop their own copy of data from packs that the newest index doesn't list.

## Format versions

- The keyring's `format` is the version of this protocol the vault uses. A device that doesn't know it stops syncing and asks the person to update the app.
- Each read marker lists in `formats` the versions its device can use. A device raises `format` in a new keyring version only when every current device's latest marker lists the new version.
- A change to anything in this document that a device of the current format couldn't read needs a new format version. Adding a field that readers may ignore doesn't. Unknown name prefixes are ignored.
- The magic `JSY1` names the sealing format, which changes only with a new format version.

Format 1 is this document.

## Encodings

Values are binary property lists, as Swift's `PropertyListEncoder` writes them with `outputFormat = .binary`. These are the keys and types, which both apps use exactly; `?` marks a key that's left out when it has no value.

```
PublicKeys    { agreement: data, mldsa: data, p256: data }
Signatures    { mldsa: data, p256: data }
SealedKey     { encapsulated: data, ciphertext: data }
Device        { id: string, keys: PublicKeys, addedAt: date }
Removed       { id: string, keys: PublicKeys, lastLog: integer }
Details       { name: string, kind: string }                  kind: "mac", "iphone" or "ipad"
Signed        { payload: data, signer: string, signatures: Signatures, recoveryProof?: Signatures }
Payload       { format: integer, app: string, vault: string, version: integer, parent: data,
                createdAt: date, closed?: bool, devices: [Device], removed: [Removed],
                recovery: PublicKeys, roles: {string: string}, keyID: data,
                vaultKeys: [{recipient: string, key: SealedKey}],
                earlier: [{keyID: data, key: data}], details: data }
Envelope      { signer: string, keyring: data, signatures: Signatures, body: data }
Log           { after: {string: integer}, operations: [Operation] }
Operation     { entity: string, changes?: data, tombstone?: Tombstone }
Tombstone     { id: string, heads: data, deletedAt: date, device: string }
Snapshot      { covers: {string: integer}, at: date,
                entities: [{entity: string, document: data, tombstones: [Tombstone],
                            arrivals: [{device: string, number: integer}]}] }
Seen          { applied: {string: integer}, keyring: data, at: date, formats: [integer], app?: data }
PairRequest   { device: Device, details: Details }
PairReply     { version: integer, id: data, requester: PublicKeys }
```

- **Keys:** `agreement` is X-Wing's raw public key, `mldsa` ML-DSA-65's raw public key, and `p256` the uncompressed X9.63 point (65 bytes).
- **Signatures:** `mldsa` is pure ML-DSA-65 with an empty context. `p256` is ECDSA with SHA-256, as raw `r ‖ s` (64 bytes), not DER. `recoveryProof` signs the same bytes as the keyring's own signatures.
- **Strings:** the vault ID, device IDs and the recipient `recovery` go into HKDF salts, HPKE data and signed messages as UTF-8. Hex is lowercase. The signer and recipient for the recovery key is the literal `recovery`.
- **Automerge:** `heads` is the document's change hashes, sorted, 32 bytes each, joined.
- **Dates** are property list dates.

## The store

```swift
public protocol ObjectStore: Sendable {
    func list(_ prefix: String) async throws -> [String]   // in no particular order
    func get(_ name: String) async throws -> Data
    func create(_ name: String, _ data: Data) async throws // throws alreadyExists if it can tell
    func delete(_ name: String) async throws               // does nothing if it's gone
}
```

| Store | Used by | Notes |
| --- | --- | --- |
| CloudKit, the private database, zone `Vault` | people | One record per object, `data` up to 200 KB, an asset above that. `create` fails when the name exists. Listing fetches only record names. Needs the CloudKit service in the app's entitlements. |
| iCloud Drive, a folder in the app's ubiquity container outside `Documents/` | caniretireyet | `create` can't tell that a name exists. Only keyring versions and pairing messages are written by more than one device, and the rules above handle both. Files are written beside their name and then moved into place. Files may need downloading before they're read. The folder isn't shown in the Files app. |
| A local folder | tests, and trying sync on one Mac | `create` hard-links a finished file into place, so it fails when the name exists. |

Deleted objects may stay with the store for a while; iCloud Drive keeps some for up to 30 days. They're sealed, so this matters only if a vault key leaks later.

## Each device's own copy

- The device keeps its copy and its sync state outside the store, never in a synced folder.
- The copy is protected at rest: by the app's own encryption, as people's SQLCipher database is, or at least by Data Protection (`completeUntilFirstUserAuthentication`) on iPhone and iPad and by FileVault on a Mac.
- The device keys never leave the device: not in iCloud Keychain, not in a backup that restores to another device. A copy of the app's data moved to a new device, by a backup or Migration Assistant, arrives without keys, so that device joins as a new one.

## Moving an app to encrypted sync

For an app whose data is in iCloud Drive in plain files today, such as caniretireyet. The app writes its own plan of what becomes which entity; these are the rules it keeps.

1. **The person starts it**, on one device, because they have to save the recovery code. Until then nothing changes.
2. **Read everything first.** The device waits until every plain file is downloaded, then turns each one into entities with IDs derived from the data. Importing the same data twice then changes nothing.
3. **Set up the vault** (keyring version 1), wait for the check in "Two vaults", and write the first snapshot and read it back.
4. **Leave a marker** in the plain library, such as `MOVED.json`, saying that the library moved and that this app version or a later one is needed. An updated app on another device sees it, stops using the plain files, and offers to join.
5. **Keep bringing changes in.** Until the plain library is gone, the device that moved it watches the plain files for changes from devices that haven't been updated. It turns the difference between a file and the version of it that it last brought in into its own edits, so fields nobody changed there don't overwrite newer edits in the vault.
6. **Remove the plain files** once the person agrees, when every device they use has joined. Tell them that iCloud Drive may keep deleted files in Recently Deleted for 30 days.
7. Every step can be repeated, so the app can be stopped anywhere. The marker is written only after the snapshot is read back.

## What every implementation tests

- Random offline sessions on three devices, with edits, deletions and syncs in any order, end with the same entities everywhere.
- Stopping at any step of a sync loses nothing.
- Nothing readable leaves the device: no field value, name or device name appears in the store's bytes.
- An object that was changed, moved to another name, or replaced under its own name isn't applied, and the problem is shown.
- The store can't add a device of its own, or make up a vault for the recovery code. Re-encoding a keyring version doesn't change which version wins.
- A removed device reads nothing written afterwards, and nothing it writes afterwards counts: logs, snapshots, read markers, or a late sibling of its removal or of an earlier version.
- Two keyring versions with the same number: every device picks the same one, a device being removed can't win, devices that removed each other stop until the recovery code settles it, and the loser's change lands on top with a new key.
- A device restored from an older backup starts over, and none of its edits are lost.
- A wrong, used or expired pairing code gets nothing, and two requests at one place are both refused.
- The recovery code restores everything. Changing it needs the current code, and the old code opens nothing written afterwards.
- A deleted entity is erased everywhere, from the store too, once every device has seen the deletion, and not before.
- Each genesis change has its fixed hash.

## Changes from people's first version

people's first implementation (its `docs/sync.md` and `Sources/PeopleKit/Sync`) is the base of this design. Two reviews found these problems, which format 1 fixes. people adopts the format before its first release, so it needs no migration.

| Problem in the first version | Format 1 |
| --- | --- |
| Any object counted when signed by a current **or removed** device, under any vault key it ever had. A removed device could write a snapshot whose `covers` made every device skip another device's logs. | Each kind of object names who may sign it. Nothing a removed device wrote is read after its removal; the snapshot written with the removal carries its edits up to `lastLog`. |
| A device restored from its own backup kept its keys, wrote log numbers and Automerge changes a second time, and treated the clash as its own earlier upload, so those edits were lost. | A device checks its own log numbers against the store, and starts over under a new ID when its database went back. An existing name is read back before it's taken as the device's own. |
| A pairing code of 12 characters, 60 bits, could be worked out from the place name within the ten minutes by a store with enough computing, which could then put in its own request. | 20 characters, 100 bits, and a confirmation number. |
| The recovery code could never change, so a leaked code worked for good. | It can change, with the current code. |
| Keyring versions were named `keys/<n>`, which needs a store that refuses to create an existing name, and vault keys were numbered, which two siblings would both use. | Versions named by the hash of their payload, rules for forks with finality, and vault keys named by key ID. |
| The requesting device chose its own ID unchecked, so it could replace another device or call itself `recovery`. | The offering device checks the ID. |
| An object that failed its check was skipped, and that device's later logs waited for it silently. | Sync shows a problem. |
| A store holding back a keyring version went unnoticed. | Each envelope and read marker names its writer's keyring version. |
| A device could edit an entity it had deleted, which breaks devices that already erased it. | A dead entity is never edited; bringing it back makes a copy. |
| Object sizes were exact. | Padded. |
| Labels began with `people/` and nothing said which app or format an object belonged to. | Labels `j23n-sync/1/…`, the app ID and `format` in the keyring, and read markers that list what each device supports. |

## Open questions

- **A shared package.** Two apps implementing the same cryptography twice is twice the risk. Once caniretireyet's version works, move the parts every app needs into one Swift package, such as j23n/synckit: sealing, the keyring, pairing, recovery, logs, snapshots, read markers, and the CloudKit and iCloud Drive stores.
- **Pairing against an attacker who has the code and the store.** A commit-then-reveal exchange would make the confirmation number impossible to match by trying keys: the new device first sends a hash of its request, the offering device answers with a random value, and the number covers both. It costs one more round trip.
- **Large snapshots.** A snapshot is one object. If an app's grows past about 50 MB, split it into parts with a manifest, in a new format version.
- **To check:** that automerge-swift builds a genesis change byte for byte the same on every platform and version (the fixed-hash test catches it), and what Automerge does with two different changes from one actor with the same sequence number. "Starting over" assumes it refuses them.
- **An outside review**, before anyone but the author relies on it.
