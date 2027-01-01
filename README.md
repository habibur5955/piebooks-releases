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
6. [Clients and work](#clients-and-work)
7. [Updates, backups and removing PieBooks](#updates-backups-and-removing-piebooks)
8. [Questions](#questions)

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
- **Clients** and **Team** hold a page for everyone you work with: what they paid or were paid, what is open, their projects, tasks and notes.
- **Reports** covers a month, quarter, half-year, year, the last 3 to 24 months or any months you choose, and saves it as PDF or CSV.
- **Finance** reminds you of renewals, such as domains and tools you pay for, also for clients.
- On the Dashboard and in Reports, tap a figure to see what is behind it.
- One payment for two things: open the entry and press **Split**. Money that went back: press **Refund**.
- When a month is finished, close it in **Settings > Your business**, so nothing in it changes by accident.
- Right-click almost anything for its quick actions. On a phone, press and hold.

![What is behind a figure](pictures/explore.png)

## Clients and work

- **Today** gathers what needs you now: tasks, follow-ups, payments and renewals.
- **Leads** are people who may hire you. Keep notes, set the next step, and move them along your own stages. When one says yes, press **Won**: they become a client, with their first project.
- **Projects** have a price, payment parts such as half now and half at the end, tasks and notes. A part goes into **Dues** when you ask for it, or when you mark the project delivered.
- **Tasks** are for you or your team. Drag them across the board: to do, in progress, waiting, to check, done. A task can have steps, notes, links and a date, and can repeat. The calendar shows everything with a date.

**Email from your own address.** Under **Settings > Connections > Email**, choose who hosts your email and enter your address and its password. Then send clients a welcome, a payment reminder or a receipt, and invite clients and your team. You see each email before it goes, and can change the templates. The password stays on your device.

**Leads from a form, and pages for your team and clients.** These need a small web address of your own, called a hub, that is awake when your devices are not. It is optional. With it you can share a form, put it on your website, receive leads from other services through a webhook, and give a team member a login, or just a private link, to their own tasks. There they have a board of their own, where they tick off steps, move tasks along, write updates and add tasks. What is ready for you to look at waits under **To check**. A client can get a login too: they see their projects, what is needed from them and their payments, and can ask for something new. Both can read and sign **Agreements** you send them, and your team finds your **Docs** and the private notes you share with them on their page. The hub never gets your books. [Contact us](https://slashpie.com/contact/) to set one up.

## Updates, backups and removing PieBooks

**Updates:** PieBooks tells you on the Dashboard when there is a new version. On Windows, press **Update now**. On Android, press **Download** and open the file. Your books stay as they are.

**Backups:** use **Settings > Export JSON** now and then, and keep the file somewhere else. It holds everything and brings it all back with **Import**. This matters most if you have not connected GitHub, because then your books are only on that one device.

**Removing:** export your books first if you want to keep them. On Android, removing the app also removes the books on that phone. Your GitHub repo stays, and connecting to it again brings your books back.

## Questions

**Who can see my books?** Only you. They are on your own devices, and in your private repo if you connect one. There is no PieBooks account and no PieBooks server. A team member with a login or a private link sees only their own tasks, with their notes and the project's name, the docs you share with them, the private notes you choose to show them, and agreements you send them to sign. They never see prices or payments, except what you owe them if you turn that on, or what you write in those. A client sees only their own projects, payments and tasks, and the title and status of other tasks you marked **Client sees it**. You can leave the payments out.

**Can I use it without GitHub?** Yes, on one device.

**Is there a version for iPhone or Mac?** No.

**GitHub did not accept the code.** Codes stop working after 15 minutes. Press **Get a new code** in PieBooks.

**PieBooks refuses my repo.** It must be private, and used only for PieBooks.

**Something else?** [Contact us](https://slashpie.com/contact/).

---

This repo holds only the installers and this guide. The "Source code" files that GitHub adds to each release contain just this page.

Made by [SlashPie](https://slashpie.com). © 2026 SlashPie. All rights reserved.
