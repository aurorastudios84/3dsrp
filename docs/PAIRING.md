# Account ID and pairing code

The New 3DS direct client asks for these values under **Consoles > Add console**:

| Field | What to enter |
| --- | --- |
| Console IPv4 address | Your PlayStation's local network address, not the 3DS address. |
| PSN account ID (Base64) | The encoded account ID for the PlayStation user you want to connect as. |
| 8-digit Remote Play code | The temporary code displayed by your console's Remote Play settings. |

For the original 3DS relay client, pair the console in the Android or Windows
companion instead. The address entered on the relay handheld is the companion's
address, as explained in the [README](../README.md#start-playing).

## Get the account ID

If you already use Chiaki or chiaki-ng with the same PlayStation account, you can
reuse that account's Base64 ID. A username, email address or password does not go
in this field.

An optional third-party resource is [PSNAccountID.com](https://psnaccountid.com/):
enter your PSN Online ID (username) and copy the result labelled **Encoded ID for
Chiaki**. No PSN password or session cookie is needed for this lookup.

For Base64 input, copy all 12 characters, including the final `=`. The decoded
value must be eight bytes. If you already have a decimal numeric account ID,
convert that number to eight little-endian bytes before Base64 encoding it;
encoding the digits as plain text produces the wrong value. Keep the full number
as text when copying from a spreadsheet so it is not rounded.

## Get the separate pairing code

Enable Remote Play and open the console's pairing screen:

- **PS5:** Settings > System > Remote Play > Pair Device (called Link Device in
  some interfaces).
- **PS4:** Settings > Remote Play Connection Settings > Add Device.

Enter the displayed eight-digit code in the Remote Play code field, preserving
any leading zeroes. If it expires, reopen the pairing screen for a fresh code.
It is separate from both the Base64 ID and any four-digit console login passcode.

Keep the devices on the same trusted local network for initial setup. If the
account ID is rejected, check that you copied the encoded result completely,
without spaces, and used the intended PlayStation account.

Sony documents the console settings in its [Remote Play setup guide](https://www.playstation.com/en-us/support/games/playstation-remote-play-on-pc-and-mac/).
