# Encrypted sync

How j23n's apps keep a person's devices in step through storage that can't read anything. Every device has a full copy and works offline. The store (iCloud) holds only sealed objects with random or numbered names. Edits merge with [Automerge](https://automerge.org).

This is format 1. j23n/people implemented it first, and caniretireyet follows it. An app that syncs follows this document. Where an app differs, its own docs say how and why. Nobody outside has reviewed this design yet. Someone should before anyone but its author relies on it.

## What it protects

| Someone with | Can learn or do |
| --- | --- |
| The store: the iCloud account, or Apple | How many devices and objects there are, how big they are within a padding bucket, and when they were written. They can delete objects or hold new ones back, but they can't read, change, reorder or add anything without being noticed. |
| A recording of the store and a future quantum computer | The same. The key exchange, the signatures and the ciphers are all post-quantum or symmetric with 256-bit keys. |
| The store and the recovery code | Everything |
| An unlocked device in the vault | Everything on it, and everything written while it stays in the vault |
| A device that was removed | What it already had. It can't read anything written later, and nothing it writes counts any more. |
| Someone who sees the pairing code while it's offered | Their device could ask to join. It gets in only if the person approves it by name. |

Held-back objects show up as a sync that stops or goes backwards. The devices notice, say so, and keep their own copies.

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
- Each device's **read marker** says how far it has read every log, so nothing is deleted before everyone has it.
- The **keyring** lists the devices and holds the vault key, sealed to each device. Each version is signed by a device of the version before.

## Data model

### Entities

An entity is one Automerge document. It is the unit that merges, that's deleted, and that can be erased.

- **IDs** are `<kind>:<name>`. The kind is a lowercase word the app defines, such as `person`, `note` or `valuation`. The name is a lowercase UUID for things the person creates, or is derived from a natural key, such as `valuation:<account>/<date>`, so that two devices that create the same thing offline edit the same document. IDs use letters, digits and `-_/.:`.
- **Granularity is the app's choice.** people keeps one entity per person, note, reminder and link. caniretireyet keeps one entity per library file, such as a month of history. A smaller entity merges better and can be erased on its own. A bigger one costs less per record.
- **The app's own files or tables are a projection.** The entities are the truth for everything that syncs. The app rebuilds its projection from them and never edits the projection on its own.

### Inside a document

- **Fields** sit in the root map. Their names are part of the format: never rename one, and keep fields you don't know about.
- **Values** are strings, numbers (Automerge's `F64`) or booleans. Anything that must stay exact, such as money and dates in caniretireyet, is a string in the same form as the app's files.
- **Text that two devices may edit at once**, such as a note, is an Automerge `Text` object, changed with `updateText`, so the edits merge word by word. Everything else is replaced whole.
- **Keyed records inside one document** are a map from the record's key to the record, never a list. Two devices adding the same record then share one map entry instead of adding a duplicate. Use a list only where the person chose the order.
- **Shared containers.** A map or list that every copy of a document needs, such as the record maps of a month file, is created by one genesis change. That change is built the same way on every device (a fixed actor, `00`, and time 0), so every device makes the same change with the same hash, and all of them share the same containers. Without it, two devices that create the same document each make their own container, and one hides the other.
- **Nested maps made on two devices at once don't merge.** When two devices create the same key in a map, each with a new map, one wins whole and the other's fields are hidden. Avoid this by deriving entity IDs from natural keys (fields at the root merge one by one), by flattening (`contacts.name`, `tag.family`), or by a genesis change. Where it can still happen, as for a record added on two devices at once, the app shows it to the person like any other conflict.
- **Actors.** A device's Automerge actor ID is the UTF-8 bytes of its device ID. Only one process writes with it: the app. An extension that changes data hands the change to the app instead. Two writers with one actor corrupt the document.
- **Who wrote a change** comes from the change's actor and timestamp. It's for display only. It isn't authenticated, and clocks can be wrong.

### Conflicts

Automerge picks the same value on every device without asking anyone.

- Edits to different fields both count.
- Edits to the same `Text` merge.
- Edits to the same field at the same time: every device shows the same value. When the field matters to the person, the app offers the other value too (`getAll`).
- Something that only the person can decide, such as one phone number linked to two people, goes on a list for them.

### Deleting

A deleted entity gets a **tombstone**: `{id, heads, deletedAt, device}`, where `heads` are the document's heads that the person saw when they deleted it.

- The entity is dead while some tombstone covers all of the document's current heads.
- An edit made on another device without knowing about the deletion adds a head outside the tombstone, so the entity comes back, with a note that it was deleted on one device and edited on another. Keeping it sets `acknowledged.<tombstone id>` to true. Deleting it again adds another tombstone.
- An app may skip tombstones and mark deletion with a field instead (caniretireyet's deleted files). Then nothing is erased below the document, and a deletion and an edit on two devices at once merge like any two edits.

### Erasing

A device erases a dead entity once every current device has read the log that carried its tombstone, and this device has read every log that the others had written by the time they said so. Then no edit made without knowing about the deletion can still arrive. Erasing removes the document, its tombstones and everything kept about it. The next snapshot leaves it out, and logs that held it are deleted once a snapshot covers them.

- Erasing works on whole documents. A live document keeps the history of every value it ever held. Something that must be erasable on its own is its own entity.
- A device that hasn't synced for a long time holds up erasing and the deletion of old logs. After 90 days without a read marker, the app asks whether to remove that device.

### What doesn't sync

- Anything the app can fetch or work out again, such as prices or caches.
- Large data that only one device writes, such as people's imported message history, goes in an **app stream** instead of entities ("App streams").

## Keys

No cryptography is written here. Everything comes from Apple's CryptoKit, or [swift-crypto](https://github.com/apple/swift-crypto) on Linux. How the pieces fit together is ours, and is what a reviewer should look at.

| Key | What it is | Where it lives |
| --- | --- | --- |
| Vault key | 32 random bytes. A new one replaces it when a device is removed or the recovery code changes. Its key ID is the first 8 bytes of `HKDF-SHA256(vault key, salt: vault ID, info: "j23n-sync/1/key-id")`. | In the keyring, sealed to each device and to the recovery key. Earlier vault keys are sealed under the current one. |
| Object key | 32 random bytes per object, for AES-256-GCM. Wrapped with AES-KW (RFC 3394) under `HKDF-SHA256(vault key, salt: vault ID, info: "j23n-sync/1/wrap")`. | In the object's header |
| Device keys | X-Wing (ML-KEM-768 with X25519) for receiving the vault key with HPKE, and ML-DSA-65 and P-256 for signing. A signature counts only if both verify, so a forger has to break both. | Signing keys in the Secure Enclave where there is one. The X-Wing seed and any software signing key in the Keychain, `AfterFirstUnlockThisDeviceOnly`, not synchronized. |
| Recovery key | The same three kinds of key, derived from the recovery code's 32 characters as UTF-8: `HKDF-SHA256(code, salt: app ID, info: "j23n-sync/1/recovery/<part>")`, where the part is `x-wing`, `ml-dsa`, or `p256/<attempt>` with attempts from 0 until the bytes make a valid P-256 key. | Nowhere. The person keeps the code. |
| Pairing key | `HKDF-SHA256(code, salt: app ID, info: "j23n-sync/1/pair/<purpose>")`, from the pairing code's 20 characters as UTF-8 | Nowhere. The code lives ten minutes. |
| Local key | Encrypts the device's own copy, where the app encrypts it itself (people's SQLCipher database) | Keychain, like the device keys |

HPKE uses the ciphersuite `XWingMLKEM768X25519_SHA256_AES_GCM_256`, with info `"j23n-sync/1/vault-key"` and the authenticated data `<vault ID>|<recipient>|<key ID in hex>`.

**Codes.** Both codes use the 32 characters `ABCDEFGHJKLMNPQRSTUVWXYZ23456789`, which are hard to mistake for each other. Spaces and dashes are ignored and lowercase is accepted.

- The **recovery code** is 30 random characters (150 bits) and 2 check characters, the first two bytes of `SHA-256("j23n-sync/1/recovery-check/" + the 30)`, each mod 32. It's shown as eight groups of four.
- The **pairing code** is 20 random characters (100 bits), shown as five groups of four and as a QR code holding `j23n-pair:<app ID>:<the 20>`. It works once, for ten minutes.

## Sealed objects

Every object except `keys/` and `pair/` is sealed in the same way.

1. **Encode** the value as a binary property list (Swift's `PropertyListEncoder`). Compress it with zlib: 4 bytes of original size, big-endian, then the stream. A reader refuses more than 256 MB.
2. **Sign** it. The envelope is `{signer, keyring, signatures, body}`: the signer's device ID, the keyring version it had, the two signatures and the compressed body. Both signatures cover `"j23n-sync/1/object\0" + name + "\0" + keyring as decimal + "\0" + body`.
3. **Pad** the encoded envelope. The padded plaintext is its length (4 bytes, big-endian), the envelope, then zeros: up to 4 KiB, or above that up to the next multiple of 2^(⌊log2 n⌋ − 3) bytes, which adds at most 12.5%.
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

## The keyring

The keyring says who is in the vault. It's stored in plain view, signed, because a new device must be able to check it before it has any key.

```
Signed  { payload: bytes, signer, signatures, recoveryProof? }
          signatures over "j23n-sync/1/keyring\0" + payload
Payload { format, app, vault, version, parent, createdAt,
          devices: [{id, keys, addedAt}],
          removed: [{id, keys, lastLog}],
          recovery: public keys,
          roles: {role: device ID},
          keyID, vaultKeys: [{recipient, sealed}],
          earlier: [{keyID, sealed}],
          details: sealed {device ID: {name, kind}} }
```

- `format` is the protocol version ("Format versions"). `app` is the app's bundle ID. `vault` is a lowercase UUID, made once.
- `parent` is the SHA-256 of the parent version's whole object, empty in version 1.
- `vaultKeys` holds the current vault key sealed to each device and to `recovery`. `earlier` holds every older vault key the signer knows of, sealed with the current one under the name `earlier/<key ID>`.
- `details` holds the devices' names, sealed under the name `details/<version>`, because the store has no need for them.
- `roles` names the device that writes an app stream, such as people's `importer`.
- `recoveryProof` is a signature by the recovery key. It's on version 1 and on every version that changes `recovery`, so a recovery code can tell the real vault from one the store made up.

A version is stored as `keys/<version>/<SHA-256 of the object, in hex>`.

### Checking a version

A version C is a valid child of version P when:

1. `C.vault` and `C.app` are P's, `C.format` is P's or higher, `C.version` is `P.version + 1`, and `C.parent` is P's hash.
2. Its signer is a device in `P.devices` or `recovery`, and both signatures verify with that signer's keys in P.
3. `C.removed` contains `P.removed`, and no ID in `C.removed` is in `C.devices`. Device IDs are unique lowercase UUIDs.
4. A device in `C.removed` but not in `P.removed` has no role in C.
5. If C removes a device or changes `recovery`, its key ID is new.
6. If C changes `recovery`, its `recoveryProof` verifies with the new recovery key.

A version that fails is ignored and shown as a problem.

### Forks

Some stores can't create a name only if it's missing, and two devices can change the keyring at once anyway. So two valid children of one version can exist. Every device picks the same one, by these rules in order:

1. A child signed by `recovery` wins over one signed by a device.
2. A child whose signer another child removes loses. A device that's being removed can't undo it by writing a sibling.
3. The lowest hash wins.

A version counts only when it and every version before it won. A device whose version lost writes its change again on top of the winner, keeping the new vault key it had made, if any. Devices keep the vault keys of losing versions that they can open, for reading only, because the loser may already have sealed objects with them.

When two devices remove each other, rule 3 decides, and the device that lost finds itself removed. If that wasn't the person, the recovery code settles it by rule 1.

## Objects in the store

| Name | Holds | Counts only when signed by |
| --- | --- | --- |
| `keys/<version>/<hash>` | A keyring version | See "Checking a version" |
| `log/<device>/<n>` | Edits made on one device, numbered from 1 with no gaps | That device, while it's current. Once it's removed, its logs aren't read any more ("Removing a device"). |
| `snap/<random>` | Every entity at one point | A current device |
| `seen/<device>/<n>` | How far that device has read | That device, while it's current |
| `pair/<place>/request`, `pair/<place>/reply` | The two messages that add a device | Nobody: they're protected with the pairing code |
| `<stream>/<random>`, `<stream>-index/<n>` | An app stream, such as people's `hist/` and `index/` | The device the stream's role names |

- An object is never changed, only created or deleted.
- Names use lowercase letters, digits, `-` and `/`, never `.`, because the CloudKit store turns `/` into `.`. A name that doesn't fit is ignored. iCloud Drive's conflict copies are ignored this way.
- An object that opens but fails its check, or is sealed under a key the device doesn't have, isn't applied. The device shows that sync has a problem. A log that can't be applied stops that device's log there, because later logs build on it.
- An object whose envelope names a keyring version newer than any the device can find means the store is holding the keyring back. The device stops writing and says so.

### Bodies

```
Log      { after: {device: n}, operations: [{entity, changes?, tombstone?}] }
Snapshot { covers: {device: n}, at, entities: [{id, document, tombstones}] }
Seen     { applied: {device: n}, at, formats: [Int], app: {…} }
```

- `after` is how far the writer had read every log when it wrote this one. A reader applies log `n` of a device only after its log `n − 1`, and after it has read every other log as far as `after` says, but no further than a removed device's `lastLog`. That way a tombstone never arrives before the edits it names. A reader that can't go on, because a log it needs is gone or belongs to a removed device, applies the snapshots.
- `changes` are Automerge's encoded changes since the last log. After a device re-sends everything, they're whole documents. Applying the same changes twice changes nothing.
- A snapshot's `covers` is how far its writer had read every log. A device that applies it treats those logs as read.
- `seen.app` is for an app's own needs, such as the index number people's history has reached.

## Syncing

A sync is one pass through these steps. Each step records what it did in the device's own database before the next, so stopping anywhere loses nothing. Objects waiting to go up sit in an outbox, written in the same transaction as the change that made them.

1. **Keyring.** List `keys/`, check new versions, and follow the winners. If this device isn't in the current version, it has been removed: it stops and says so. If the newest version is older than one this device already has, the store went backwards: it stops and says so.
2. **Own log.** If `log/<this device>/<n>` exists for an `n` this device hasn't written yet, the device's database went back, for example to a backup. It becomes a new device ("Starting over as a new device").
3. **Upload** the outbox. An object that already exists under its name was sent just before the app stopped.
4. **Snapshots**, on a device that has read nothing yet, or when a log it needs is gone: apply every snapshot from a current device.
5. **Logs.** Apply other devices' logs in order, as "Bodies" says.
6. **Removed devices.** If this device read more of a removed device's log than its `lastLog`, it puts every entity in its outbox and sets that device back to `lastLog`. What it had read reaches the others as its own edits.
7. **Write a log** from the outbox, in parts of about 1 MB.
8. **App streams.**
9. **Read marker.** Write `seen/<this device>/<n>` when what it has read changed, then delete its older markers.
10. **Clean up.** Erase entities as "Erasing" says. Write a snapshot when 64 logs aren't covered by one, when the newest is 30 days old and something isn't covered, or after erasing. Read it back before deleting older snapshots that it covers. Delete logs that the newest snapshot covers and that every current device has read, every log of a removed device once the newest snapshot covers its `lastLog`, and removed devices' read markers.

The store's listing may be incomplete for a while, as iCloud Drive's is on a new device. A step that finds less than it expects tries again on the next sync, unless it found something older than what the device already has.

### Starting over as a new device

A device whose database went back, or that joins a vault again after being removed, takes a new device ID, and with it a new Automerge actor. It forgets everything tied to the vault, puts every entity in its outbox, and joins again. That way it never writes a log number or an Automerge change number twice.

## Adding a device

1. A device in the vault (the **offering device**) shows a pairing code.
2. The new device makes its keys and a new device ID. It writes `pair/<place>/request`: its ID, public keys, name and kind, sealed with AES-GCM under the pairing key `request`. `place` is the first 16 bytes, in hex, of the pairing key `place`.
3. The offering device opens the request and checks that the device ID is a lowercase UUID that isn't in `devices` or `removed`. The person approves the device by its name, with Touch ID or Face ID.
4. The offering device writes a keyring version that adds the device. Then it writes `pair/<place>/reply`, sealed under the pairing key `reply`, holding that version's number and hash and the new device's public keys. It deletes the request.
5. The new device checks that the reply names its own keys, then fetches the version with that hash. It trusts that version and its parent. If a sibling wins instead, it follows the winner and waits for a version that lists it, which the offering device writes when it re-applies its change. Then it deletes the reply and syncs.

The code never goes through the store. With 100 bits, the store can't work out the code from the place name within the ten minutes, so it can't put in its own request. Someone who works it out later finds public keys and a device name.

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
3. Open the vault key sealed to `recovery`.
4. Make a new device, and write a version signed by `recovery` that adds it. The person picks which old devices to remove; by default all of them, since recovering means they're lost.

**Changing the code.** Any device can make a new recovery code: it writes a version with the new recovery keys, a `recoveryProof` by them, and a new vault key. It keeps the new recovery keys in the Keychain until that version has won, in case it has to write it again, then deletes them. The old code then opens only what was written before. Changing the code doesn't undo a recovery someone already made with the old code, so check the list of devices afterwards.

## App streams

An app stream holds large data that one device writes and the others only read, such as people's imported message history. It's an app's own extension.

- The keyring's `roles` names the device that writes it. Objects of the stream count only when that device signed them. Another device takes over by writing a version that changes the role. Removing the device clears its role.
- Data goes in packs, `<stream>/<random>`, of up to about 4 MB. An index, `<stream>-index/<n>`, lists the current packs, so a device can load the newest first. Readers delete what no current index lists.

## Format versions

- The keyring's `format` is the version of this protocol the vault uses. A device that doesn't know it stops syncing and asks the person to update the app.
- Each read marker lists in `formats` the versions its device can use. A device raises `format` in a new keyring version only when every current device's latest marker lists the new version.
- A change to anything in this document that a device of the current format couldn't read needs a new format version. Adding a field that readers may ignore doesn't. Unknown name prefixes are ignored.
- The magic `JSY1` names the sealing format, which changes only with a new format version.

Format 1 is this document.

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
| iCloud Drive, a folder in the app's ubiquity container outside `Documents/` | caniretireyet | `create` can't tell that a name exists, so two writers can race. Only keyring versions can, and they're named by hash. Files are written beside their name and then moved into place. Files may need downloading before they're read. The folder isn't shown in the Files app. |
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
3. **Set up the vault** (keyring version 1), and write the first snapshot and read it back.
4. **Leave a marker** in the plain library, such as `MOVED.json`, saying that the library moved and that this app version or a later one is needed. An updated app on another device sees it, stops using the plain files, and offers to join.
5. **Keep bringing changes in.** Until the plain library is gone, the device that moved it watches the plain files for changes from devices that haven't been updated. It turns the difference between a file and the version of it that it last brought in into its own edits, so fields nobody changed there don't overwrite newer edits in the vault.
6. **Remove the plain files** once the person agrees, when every device they use has joined. Tell them that iCloud Drive may keep deleted files in Recently Deleted for 30 days.
7. Every step can be repeated, so the app can be stopped anywhere. The marker is written only after the snapshot is read back.

## What every implementation tests

- Random offline sessions on three devices, with edits, deletions and syncs in any order, end with the same entities everywhere.
- Stopping at any step of a sync loses nothing.
- Nothing readable leaves the device: no field value, name or device name appears in the store's bytes.
- An object that was changed, or moved to another name, isn't applied, and the problem is shown.
- The store can't add a device of its own, or make up a vault for the recovery code.
- A removed device reads nothing written afterwards, and its new logs, snapshots and read markers don't count.
- Two keyring versions with the same number: every device picks the same one, a device being removed can't win, and the loser's change lands on top.
- A device restored from an older backup becomes a new device, and none of its edits are lost.
- A wrong, used or expired pairing code gets nothing.
- The recovery code restores everything, and an old code opens nothing written after it was changed.
- A deleted entity is erased everywhere, from the store too, once every device has seen the deletion, and not before.

## Changes from people's first version

people's first implementation (its `docs/sync.md` and `Sources/PeopleKit/Sync`) is the base of this design. A review found these problems, which format 1 fixes. people adopts the format before its first release, so it needs no migration.

| Problem in the first version | Format 1 |
| --- | --- |
| Any object counted when signed by a current **or removed** device, under any vault key it ever had. A removed device could write a snapshot whose `covers` made every device skip another device's logs. | Each kind of object names who may sign it. Nothing a removed device wrote is read after its removal; the snapshot written with the removal carries its edits up to `lastLog`. |
| A device restored from its own backup kept its keys, wrote log numbers and Automerge changes a second time, and treated the clash as its own earlier upload, so those edits were lost. | A device that finds its own logs ahead of its database starts over as a new device. |
| A pairing code of 12 characters, 60 bits, could be worked out from the place name within the ten minutes by a store with enough computing, which could then put in its own request. | 20 characters, 100 bits. |
| The recovery code could never change, so a leaked code worked for good. | A version may change it, with a proof by the new keys and a new vault key. |
| Keyring versions were named `keys/<n>`, which needs a store that refuses to create an existing name, and vault keys were numbered, which two siblings would both use. | Versions named by hash, with rules for forks, and vault keys named by key ID. |
| The requesting device chose its own ID unchecked, so it could replace another device or call itself `recovery`. | The offering device checks the ID. |
| An object that failed its check was skipped, and that device's later logs waited for it silently. | Sync shows a problem. |
| A store holding back a keyring version went unnoticed. | Each envelope names its writer's keyring version. |
| Object sizes were exact. | Padded. |
| Labels began with `people/` and nothing said which app or format an object belonged to. | Labels `j23n-sync/1/…`, the app ID and `format` in the keyring, and read markers that list what each device supports. |

## Open questions

- **A shared package.** Two apps implementing the same cryptography twice is twice the risk. Once caniretireyet's version works, move the parts every app needs into one Swift package, such as j23n/synckit: sealing, the keyring, pairing, recovery, logs, snapshots, read markers, and the CloudKit and iCloud Drive stores.
- **Large snapshots.** A snapshot is one object. If an app's grows past about 50 MB, split it into parts with a manifest, in a new format version.
- **An outside review**, before anyone but the author relies on it.
