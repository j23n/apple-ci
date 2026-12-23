# j23n apps on SyncKit: shared rules

These rules hold in j23n's apps that keep their data in [SyncKit](https://github.com/j23n/synckit): caniretireyet, localgallery, localmusic and people. They come from j23n/apple-ci (`claude/synckit.md`), and each of those apps keeps a copy in `.apple-ci/claude/`. Don't edit the copy. Where the app's own CLAUDE.md disagrees with this file, the app's file wins. SyncKit's README says how an app uses it, and its docs/FORMAT.md what goes into the store.

## The pin

- **SyncKit is pinned to a commit, the same one in every app.** Move it in all of them together. Its format isn't final: read its README before moving the pin.
- automerge-swift stays at the exact version SyncKit pins. Never call `forkAt`.

## Data

- **One module owns SyncKit.** No other file imports it or touches an Automerge document. Screens see the module's protocol and value types.
- **Name by its content what two devices can make on their own:** a file by its hash or its path, a link by what it links. Everything else gets a random name.
- **Keep a collection as a map by ID,** not a list, and change only the entries that moved. Then edits on two devices merge.
- **A container that two devices could both create comes from a `Genesis`.** A test pins its hash. Never change one.
- **Never change what a field means, or the `SyncApp`'s ID.** Add a field instead. Other devices run other versions of the app.
- **Document what the app puts into SyncKit** in `docs/`: the entities, how conflicts are settled, and what the app asks the person.

## Syncing

- **After `sync()`,** work the app's own tables or files out again for `report.changed`, then call `handled(_:)`. Read `unhandledChanges()` when the app starts and after a sync that threw.
- **Send files apart from edits,** with `uploadBlobs()`.
- **Show every row of "What an app shows"** in SyncKit's README. A new field or error there gets its sentence in the app when the pin moves.
- **Only one engine opens the folder.** A widget or an extension reads what the app wrote for it into the App Group.
- **Ask for the recovery code before anything syncs.** Until sync is on, SyncKit's folder is the only copy and isn't in the device's backups: say so, and offer sync or an export.

## Keys and stores

- **Use SyncKit's `KeychainSecretStore` and `CoordinatedFolderAccess`,** not copies of them. Pass `fallsBackToLoginKeychain: true` only in tests and Debug builds.
- A `SecretStore` returns `nil` only when a secret isn't there, and throws while the Keychain is locked. Otherwise the device gives up its place in the vault.
- A `FolderAccess` throws when it can't reach the folder. It never returns an empty list then.
- The app's acknowledgments show the licenses of SQLCipher (BSD) and Automerge (MIT).
