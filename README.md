# Matra Send

> **Matra Send is now part of [Matra Connect](https://github.com/xMatthewv/Matra-Connect).** Connect sends files both ways and shows your phone's screen on your PC. It copies your Matra Send settings the first time it opens.

**Send photos, videos and files between your phone and your PC.**

Point your phone's camera at the code on your PC, tap the link and pick what to send. There's no app to install on the phone, and nothing goes through the internet.

![Matra Send](shots/send-3.png)

## Download

**On its own:** download **`Matra-Send-Setup.exe`** from the [latest release](https://github.com/xMatthewv/Matra-Send/releases/latest) and run it. You don't need any other Matra app.

**Or:** install it from **[Matra Hub](https://github.com/xMatthewv/Matra-Hub)**, which also keeps it up to date.

Windows 10 or 11 (64-bit), and a phone on the same Wi-Fi. No ads, no tracking, nothing extra.

> The installer isn't code-signed yet, so Windows may show a "Windows protected your PC" message. Click **More info**, then **Run anyway**.

## Features

- **Both ways:** phone to PC, or PC to phone
- **iPhone and Android:** it opens in the phone's own browser
- **You decide who connects:** your PC asks first, and both screens show the same number
- **Always allow** your own phone, so it only has to scan
- **Encrypted** on the way across your Wi-Fi
- **Carries on by itself** if the Wi-Fi drops or the phone goes to sleep
- **Never replaces a file:** if the name is taken, both are kept
- Sort what arrives into folders by date, history, and start with Windows
- Open a video straight in [Matra Convert](https://github.com/xMatthewv/Matra-Convert), if you have it

![Scan the code](shots/send-1.png)

![Your PC asks first](shots/send-2.png)

## How to use

1. Open Matra Send. The first time, Windows may ask about the firewall: tick **Private networks**, then **Allow**.
2. Point your phone's camera at the code and tap the link.
3. Check both screens show the same number, then click **Allow this time** on the PC.
4. Choose photos, videos or files on the phone. To send the other way, click **Send** on the PC and drop files in.

Keep the phone's screen on until it finishes.

## Good to know

- Your phone's browser says "Not Secure" because the page comes from your own PC and not a website. The files are still encrypted.
- From PC to phone, each file can be up to 2 GB. There's no set limit from phone to PC.
- On iPhone, tap **Save** on each file, or save them all as one zip.

## Privacy

Files go straight from one device to the other over your own Wi-Fi. There's no account, and the app doesn't use the internet at all. Use it on a network you trust.

## Phone can't open the page?

- Put the phone on the same Wi-Fi as the PC, not mobile data.
- Turn off any VPN on the phone or the PC.
- Check that Matra Send is allowed in Windows' firewall settings.
- Guest, hotel and school Wi-Fi often stops devices talking to each other. Your phone's own hotspot usually works.

## Uninstall

Uninstall it from Matra Hub or Windows Settings → Apps. The files you received are kept.

## Problems

[Open an issue](https://github.com/xMatthewv/Matra-Send/issues/new) and describe what happened.

## Credits

Made by **xMatthewv**: [TikTok](https://www.tiktok.com/@xmatthewv) · [YouTube](https://www.youtube.com/@xMatthewv)

Built with [pywebview](https://pywebview.flowrl.com), [pystray](https://github.com/moses-palmer/pystray), [Pillow](https://python-pillow.org), [cryptography](https://github.com/pyca/cryptography), [Segno](https://github.com/heuer/segno) and [noble](https://paulmillr.com/noble/). Full licence texts are in the app's `licenses` folder.
