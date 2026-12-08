# Casebound: your first week

You are trying Casebound beside QuickBooks for one month. Keep QuickBooks
running exactly as before. At the month's end we put a fresh QuickBooks export
against your Casebound books, account by account, and that comparison is the
whole test. Everything else you tell us is welcome; that one comparison is
what counts.

## 1. Install it

Run the setup program. If it asks, **Install for me only** needs no
administrator. It puts **Casebound** in the Start menu, and offers a desktop
shortcut and opening `.books` files by double-click; tick those or not. Your
books live wherever you save them; the program's own notes (the list of your
companies, its log) live in your user folder under `.books`. Uninstalling
takes the program away and touches no book.

## 2. Try the sample, ten minutes

Casebound opens on **Open a set of books**. Choose **Try the sample company**:
a small services business with nine months of bank and card statements, eight
of them coded, seven reconciled and the ninth waiting in the queue, with
invoices, bills, receipts and a budget. Look at the **Overview**, then
**Coding** (the bank rows waiting), **Reconcile**, **Invoices**, and
**Reports**, whose tabs hold the **Balance Sheet** and the **Profit and
Loss**. The two notes on waiting rows signed "assistant" are part of the
sample, to show where a connected assistant's words appear.

The company, the year and the period sit in the frame at the top, and the
**New** button beside them opens a check, a deposit, an expense, an invoice, a
bill or a journal entry from any screen. The year and period steer every
report and review; the work queues (Coding, the waiting documents) show
everything waiting, whatever its date. The balance sheet is as of the period's
last day, or today if the period is still running; the lists of what is
overdue are as of today. **Help**, in the rail, explains each screen in the
words QuickBooks would use.

## 3. Bring your company over

On the welcome screen it is the door **Bring one over from QuickBooks**; with
the sample open it is the same button on the **Company** screen.

In QuickBooks Online: the gear, **Tools**, **Export data**; tick every report
and list and every year the company has had. The zip QuickBooks sends, or the
folder it unzips to, is what Casebound asks for. Before you press the button,
use **Folder** beside **File** to put the new company somewhere you back up,
such as Documents; otherwise it lands beside whatever company was open. Every
account, customer, vendor, employee and transaction comes over, and when it
finishes the bar along the bottom of the window says whether the books tie
and, if the export held a trial balance, whether every account agrees with it
to the cent. Where accounts differ, **Closing**, its **Tie-outs** tab,
**Compare with QuickBooks** names each one and by how much. Send us that
screen.

To start clean instead: **Start a new company** on the welcome screen (or
**New company** at the top of the rail once one is open), then on the
**Company** screen **Load opening balances**: a CSV with an account code
column and either debit and credit columns or one signed balance column, as
of the day before your first month. The balancing amount goes to **3990
Opening Balance Equity** unless you know the owner's capital; a file that
does not balance is refused rather than plugged.

The books are one file; its backups sit beside it in a folder named after it
ending in `.snapshots`, and receipts you keep outside the book go where you
point them.

## 4. During the month

- **Bank statements**: Bank, **Import**. On a new company first **Set up a
  bank account**, which names the account in your chart a statement belongs
  to. Then **Choose a file...**, or drop the statement on the screen: CSV,
  XLSX, OFX, QFX or QBO, or a PDF statement with real text in it (a scanned
  one cannot be read; ask the bank for a CSV). Casebound knows the common
  layouts; for a CSV it does not, it offers **Set up this layout...** once.
  A payroll register or a loan statement is not a bank statement: payroll is
  entered on the **Payroll** screen and a loan payment is split on
  **Coding** with **Split...**.
- **Coding**: each waiting row is proposed an account from your rules, your
  past coding, and the invoices and bills it can match. **Accept** (or Enter)
  takes the proposal; **Rule** accepts it and makes a rule of it; **Match...**
  ties a deposit to the invoices it paid; **Split...** divides a row;
  **Exclude** sets one aside. **Accept what rules propose** posts every row a
  rule of yours matched; **Post what is ready** posts the rows that need no
  look from you, the ones matched by rules you ticked **Auto-add** on the
  **Rules** tab. A row that could be an invoice, a bill, an entry already in
  the books or the other half of a transfer waits for you, and so does a
  proposal from memory or from an assistant. So does a row that could be a
  bank line already here, come in a second time from another download: it
  names the row it could be. If it is that line over again, **Exclude** it;
  if it is a line of its own, accept it.
- **Checks and deposits** you make by hand: **New** at the top of the window,
  or **Register**, then **Write a check** or **Record a deposit**.
- **Sales and purchases**: **Invoices** and **Bills**, or **New**. An invoice
  prints or saves as a file to send; the payment against it is matched when
  the deposit arrives in the bank rows.
- **Receipts**: attach a receipt to an entry from the entry itself. A
  connected assistant can read a bill, receipt or payroll sheet and propose
  the entry it describes: **Import** under Bank, its **Documents** tab, drop
  the file there, and **Accept it** once it has been read.

Nothing posted is ever edited. A mistake is reversed and re-entered, which is
what **Fix it** on an entry does, so the history always shows what happened.
Three cases go their own way: a bank row coded wrongly is undone on
**Coding**, under its **Coded** tab; a wrong invoice or bill is voided on its
own screen; and an entry already ticked on a finished reconciliation stays as
it is.

## 5. At the month's end

1. **Reconcile** each bank and card account against its statement: **Start
   reconciling...** (the first statement needs only its date and ending
   balance), then **Mark all cleared** ticks what the statement's own import
   produced, and anything you entered by hand you tick yourself against the
   statement. When the difference is zero, **Finish now**.
2. **Closing**, under Month end: choose the month at the top of the screen.
   The checklist names anything still waiting (rows uncoded, invoices in
   draft, a statement not reconciled). The button names the month, **Close
   October 2026**; it asks first if anything is still open.
3. **Tie-outs**, the tab beside it: **Run them again**, then **Compare with
   QuickBooks**. Export the company from QuickBooks again as in step 3, with
   the trial balance dated at the month's end and on the same basis you keep
   the books (a cash-basis export leaves out receivables and differs for that
   reason). The comparison is at the export's own date, account by account.
   Send us that screen, whatever it says.
4. **Taxes**, under Month end, once a few months are in: **Tax settings**
   says what kind of entity this is and who owns it; **Tax lines** puts
   each account on a line of the return; **Year end** then says where the
   year will land and what the tax on it will be, for the company and for
   you, with the next estimated payment by when. Your own figures (your
   W-2, your spouse's, the children) are typed on Tax settings and kept in
   your own folder, never in the company's file. It is an estimate; the
   accountant still files.

## 6. An assistant, if you use one

If you have Claude Code or Codex: **Help**, then its **AI Assistant** tab,
and **Connect** beside the one you use. Connecting gives it the books in
general, so start a new conversation and name the company you mean. A new
company starts at the **Suggest** level: the assistant reads everything, its
drafted entries wait on the **Journal** and its proposed codings in the
coding queue, and you post. The level only limits the assistant; you are
never limited in the window. If you want it to set up accounts or post for
you, raise the level on the **Company** screen; at the higher levels,
anything it asks you to approve waits on the Overview. It uses your own
subscription, not ours.

## 7. When something goes wrong

- **Backups**, the tab beside **Company** under Setup: **Back up now** before
  anything you are unsure of. To go back to a copy: choose it, **Restore the
  chosen copy...**, look it over, then **Use the restored copy**; until that
  last step the live books are still the ones you had. The tick box **Take a
  copy when a company is closed and once a day** does so whenever something
  changed, and under **A copy somewhere else**, **Choose a folder...** keeps
  one on another drive or folder.
- **Make a file to send**, on the same screen, writes a report for us: the
  program's version, the shape of the books in counts, and its log on this
  machine with file paths, the names it knows and amounts taken out. It is a
  long file and it does not catch everything, and a command the program
  refused is kept as you typed it: skim it, take out anything you would not
  send, then email it to the address this program came from, with two lines
  on what you were doing. Nothing leaves your machine unless you send it.
- A figure that looks wrong is the most useful thing you can send. Say which
  screen, which account and what QuickBooks shows.

## 8. What we know is rough

- Changing the type of a bank or card account after it has been reconciled
  confuses the Reconcile screen's own figures. Leave account types as they
  came over.
- On a large company the first visit to Closing waits a few seconds while
  every tie-out runs; after that it is quick.
- A scanned PDF statement cannot be read; a CSV from the bank can.
- The window is Windows only for now.

## 9. From a terminal, if you work that way

Everything the window does, `books.exe` in the install folder does too, and
an assistant uses the same. The screens' names on the command line: the
Overview is `books dashboard` and `books todo`; Coding is `books staged
--status unmatched` and `books review`; Tie-outs is `books verify`; Compare
with QuickBooks is `books qb check <export>`; the trouble file is `books
trouble --out trouble.txt`; Year end is `books tax project` and `books tax
estimate`, and Tax settings is `books tax settings` (your own figures are `books
tax household`). A command run from an assistant's shell counts as the
assistant's: it is refused the setup commands below the assistant's level,
and your own tax figures always. `--json` goes before the command. `--book` takes a company's short name as well as
a path, `books <command> --help` explains each command, and `books assistant
help <topic>` is the same help the assistant reads.

## 10. What we ask of you

Keep the old system running for the whole month. Write down every moment you
reached for a QuickBooks word or button and could not find ours. At the
month's end send the comparison, the trouble file and that list. Thank you.
