# Omarchy TOTP

A native Quickshell overlay for searching [pass-otp](https://github.com/tadfisher/pass-otp) entries and copying time-based one-time passwords on Omarchy.

The plugin reads entries under `~/.password-store/2fa`, uses GPG/Pinentry for unlocking, and delegates clipboard handling to `pass-otp`. Copied codes are cleared automatically after 45 seconds.

## Install

Install the system dependencies:

```bash
omarchy pkg add pass pass-otp oath-toolkit
```

Set up a GPG key and password store if you do not already have one:

```bash
gpg --full-generate-key
gpg --list-secret-keys --keyid-format=long
pass init YOUR_GPG_KEY_ID
```

Install and enable the plugin:

```bash
omarchy plugin add https://github.com/hamzahasann/omarchy-totp.git --enable
~/.config/omarchy/plugins/hamza.totp/scripts/setup-menu
omarchy menu refresh
```

Press `Super + Space`, open **Trigger**, select **2FA Codes**, type to search, and press Enter to copy the selected code.

## Add an account

Paste an `otpauth://` URL supplied by the service:

```bash
pass otp insert "2fa/GitHub"
```

You can also scan or decode a QR code and pipe its URL to `pass otp insert`.

## Import Google Authenticator exports

Google Authenticator exports multiple accounts as one or more `otpauth-migration://` URLs. Save each URL in a text file and run:

```bash
~/.config/omarchy/plugins/hamza.totp/scripts/import-google-authenticator ~/Documents/totp/*.txt
```

The importer uses only Python's standard library, understands multi-part exports, deduplicates identical records in the same import, and never prints OTP secrets.

## Usage without the menu

Open or close the overlay directly:

```bash
omarchy-shell shell toggle hamza.totp
```

## Security

- OTP seeds remain encrypted in the standard `pass` store.
- GPG Agent controls passphrase caching and graphical Pinentry prompts.
- The overlay receives entry names, not decrypted OTP seeds.
- Code generation and clipboard clearing are handled by `pass-otp`.
- Google Authenticator export files contain plaintext secrets. Restrict them to mode `0600` and remove or securely archive them after import.

## License

MIT
