# Accounts and security

## Connect a service

Select AniList, Kitsu, or MyAnimeList in **Settings → Accounts**, authenticate, and choose **Synchronize**. Service and desktop workflows still need broader Linux testing.

## AniList keyring setup

Install `secret-tool` (from libsecret) and run an unlocked Secret Service provider,
such as GNOME Keyring, in your desktop session.

In **Settings → Accounts**, select AniList and choose **Authenticate**. Complete
authorization on AniList in your browser and paste the access token into Taiga.
Use **Replace AniList token...** to replace an expired or revoked token.

The token is stored in the desktop keyring. On startup, a token from an older
`accounts.json` is migrated and read back from the keyring before its plaintext
entry is removed. The data directory is restricted to `0700` and the account
file to `0600`.

If secure storage fails, Taiga reports the error. A newly entered token remains
available only for the current session and is not saved to JSON. An existing
legacy token is retained until migration succeeds. Moving the data directory
requires authorizing again because keyring entries are scoped to its path.

This keyring integration currently covers AniList only. Other services still
use the protected account file. Do not commit or share runtime account files,
and remember that migration does not remove credentials from old backups.
See [credential storage and security tests](https://github.com/Obstinus/taiga/blob/linux-port/tests/ACCOUNTS_SECURITY.md) for details.

## Storage details


AniList tokens are stored in the session's Secret Service keyring through
`secret-tool` (provided by libsecret). GNOME Keyring or another Secret Service
provider must be available and unlocked. Tokens travel to the helper through
stdin, never command-line arguments or environment variables. Keyring access
is asynchronous and each helper is terminated after 30 seconds.

The keyring entry is scoped to the absolute application data directory, using
its SHA-256 hash. Moving that directory requires authorizing again. Accounts
metadata remains in accounts.json; the data directory is restricted to 0700 and
the account file to 0600. This change protects AniList token persistence; other
services still use the account file.

On startup, an existing AniList token is written to the keyring and read back.
Only a successful matching read permits removing the old JSON entry. If this
fails, the old file remains protected and an error is shown. New tokens remain
in memory for the current process when secure storage fails; they are never
written to JSON as a fallback. Authentication is revalidated each process;
a saved `authenticated` flag is not trusted. Settings provides a replacement
action for expired or revoked AniList tokens.

Deleting the old entry does not erase historical backups or filesystem
snapshots. Keyring storage also does not isolate a token from a compromised
process running as the same desktop user.

Run isolated tests (Qt development tools, libsecret's secret-tool, dbus-run-session,
and gnome-keyring-daemon required for the keyring test):

```sh
bash tests/run_accounts_security_test.sh --keyring
```

The script uses a temporary data directory. Its failure test uses an unavailable
D-Bus address; its success test uses a separate bus and temporary XDG keyring
storage. It checks migration, persistence, replacement, deletion, restricted
file permissions, runtime authentication state, and no plaintext fallback.
