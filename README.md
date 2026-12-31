# PieBooks

**Take control of your finances.** Cash flow, accounts and dues in one place, on your own device. A simple bookkeeping app for freelancers and small service businesses, for Windows and Android.

**[Download the latest version](https://github.com/habibur5955/piebooks-releases/releases/latest)**

![The PieBooks Dashboard, with invented sample books](pictures/dashboard.png)

## Contents

1. [Install on Windows](#install-on-windows)
2. [Install on Android](#install-on-android)
3. [Start your books](#start-your-books)
4. [Use the same books on your phone and PC](#use-the-same-books-on-your-phone-and-pc)
5. [Every day](#every-day)
6. [Updates, backups and removing PieBooks](#updates-backups-and-removing-piebooks)
7. [Questions](#questions)

## Install on Windows

You need Windows 10 or 11, 64-bit.

1. Open the [latest version](https://github.com/habibur5955/piebooks-releases/releases/latest). Under **Assets**, download the file ending in `setup.exe`.
2. Open the file. Windows may show "Windows protected your PC", because the app is new and Windows does not know its publisher yet. Choose **More info**, then **Run anyway**.
3. Press **Next**, then **Install**. It needs no administrator password.
4. Press **Finish** to open PieBooks.

## Install on Android

You need Android 7 or newer, on a phone or tablet.

1. On your phone, open the [latest version](https://github.com/habibur5955/piebooks-releases/releases/latest). Under **Assets**, download the file ending in `.apk`.
2. Open the file. The first time, Android asks if your browser may install apps. Choose **Settings**, allow it, and go back.
3. Press **Install**. If Google Play Protect says it does not know the app, open **More details** and choose **Install anyway**.

These warnings are normal for an app outside the Play Store. Only install PieBooks from this page, or from a file sent by someone you trust.

## Start your books

![The first screen](pictures/start.png)

1. Choose your currency and your timezone, then press **Start with empty books**. To try PieBooks first, press **Look around with sample books**. Nothing you do there is saved.
2. Open **Accounts** and add where your money is: bank, mobile wallet, cash. Enter what each one holds today.
3. Press **New entry** and add your first income or expense.

If someone gave you a PieBooks file, or you are moving from another device, choose **Import a PieBooks file** instead.

## Use the same books on your phone and PC

This part is optional. PieBooks has no server of its own, so it keeps your books in step through a private folder of yours on GitHub, called a repo. It is free, and only you can open it.

1. Make an account on [github.com](https://github.com/signup), if you have none.
2. [Make a new repo](https://github.com/new?name=piebooks-data&visibility=private). Any name works. Choose **Private**, leave everything else as it is, and press **Create repository**.
3. Copy the address of the repo from your browser. It looks like `https://github.com/you/piebooks-data`.
4. In PieBooks, paste it on the first screen and press **Connect GitHub**. If you already have books, go to **Settings > Connections > Connect**.
5. PieBooks shows a short code. Press **Copy code and open GitHub**, sign in there and enter the code. PieBooks never sees your password.
6. If PieBooks says it needs access, press **Give access on GitHub**, choose **Only select repositories** and pick your repo. Go back to PieBooks and press **Check again**.
7. On your other device, install PieBooks and connect it to the same address.

You can work without internet. Changes are sent the next time you are online.

## Every day

- **New entry** is for money in, money out, and transfers between your accounts.
- When a client has not paid yet, set the status to **Pending**. It waits in **Dues** until you press **Record payment**. Part payments work too.
- **People and jobs** has a page for every client, with everything they ever paid.
- **Reports** covers a month, quarter, half-year, year or the last 3 to 24 months, and saves it as PDF or CSV.
- **Finance** reminds you of renewals, such as domains and tools you pay for, also for clients.
- On the Dashboard and in Reports, tap a figure to see what is behind it.
- Right-click almost anything for its quick actions. On a phone, press and hold.

![What is behind a figure](pictures/explore.png)

## Updates, backups and removing PieBooks

**Updates:** PieBooks tells you on the Dashboard when there is a new version. On Windows, press **Update now**. On Android, press **Download** and open the file. Your books stay as they are.

**Backups:** use **Settings > Export JSON** now and then, and keep the file somewhere else. It holds everything and brings it all back with **Import**. This matters most if you have not connected GitHub, because then your books are only on that one device.

**Removing:** export your books first if you want to keep them. On Android, removing the app also removes the books on that phone. Your GitHub repo stays, and connecting to it again brings your books back.

## Questions

**Who can see my books?** Only you. They are on your own devices, and in your private repo if you connect one. There is no PieBooks account and no PieBooks server.

**Can I use it without GitHub?** Yes, on one device.

**Is there a version for iPhone or Mac?** No.

**GitHub did not accept the code.** Codes stop working after 15 minutes. Press **Get a new code** in PieBooks.

**PieBooks refuses my repo.** It must be private, and used only for PieBooks.

**Something else?** [Contact us](https://slashpie.com/contact/).

---

This repo holds only the installers and this guide. The "Source code" files that GitHub adds to each release contain just this page.

Made by [SlashPie](https://slashpie.com). © 2026 SlashPie. All rights reserved.
