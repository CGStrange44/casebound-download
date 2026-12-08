# Casebound

Bookkeeping for a small business, kept on your own computer. Double-entry
books in one file: bank statements in, invoices and bills, reconciling, and a
month-end close. It is built to work beside an AI assistant such as Claude
Code or Codex, and it is complete without one.

**This is a trial build for invited testers.** It is an early version. Keep
your current bookkeeping system running beside it.

## Download

### [Download Casebound for Windows](https://github.com/CGStrange44/casebound-download/releases/latest/download/Casebound-setup.exe)

Version 0.37.48, 38 MB. Windows 10 or 11, 64-bit. There is no
account to make and nothing else to install.

## Install

1. Run `Casebound-setup.exe`.
2. **Windows will warn you first.** This build is not signed yet, so Windows
   shows *Windows protected your PC*. Choose **More info**, then **Run
   anyway**. Your browser may also ask whether to keep the file; keep it.
3. If the setup program asks, choose **Install for me only**. It needs no
   administrator password.
4. Open **Casebound** from the Start menu and choose **Try the sample
   company**.

If Windows says **Smart App Control** blocked the program, there is no way
past that for a program that is not signed, and you should not turn Smart App
Control off for this. Tell the person who invited you.

## Your first week

The [first-week guide](first-week.md) takes you from installing to the
month's end, in the program's own words. The same guide is inside the program,
in its `docs` folder.

## What it touches on your computer

- Your books are one `.books` file, saved where you choose, with its backups
  in a folder beside it.
- Nothing leaves your computer unless you send it. There is no account and
  the program does not phone home.
- Uninstalling it (Settings, Apps) takes the program away and none of your
  books.

## A newer version

Download the newest setup program from this page and run it. It installs over
the one you have and does not touch your books. If a new version has to
change a book's file, it takes a copy of the book first. Every version is
listed under [Releases](https://github.com/CGStrange44/casebound-download/releases).

## When something goes wrong

On the **Backups** screen, **Make a file to send** writes a report with file
paths, names and most amounts taken out. Read it, take out anything you would
not send, and email it to the person who invited you, with two lines on what
you were doing. A figure that looks wrong is the most useful thing you can
send: say which screen, which account, and what QuickBooks shows.

## Is this the right file?

The setup program for version 0.37.48 has this SHA-256 fingerprint:

```
ca023ae7dbd3c5c2ea0fb7ae02dc697bb97204a4ad169807a1d5ab085c9465bd
```

To check yours, open PowerShell in the folder you downloaded it to and run:

```powershell
Get-FileHash .\Casebound-setup.exe -Algorithm SHA256
```
