# Changelog

Home Assistant shows this file on the add-on's update screen. Newest first.

## 1.2.1

- Fixed: signing in failed with a server error.

## 1.2.0

- New: a "Where the money went" chart at the top of the Dashboard shows how income splits into taxes, retirement and take-home, and where take-home went, for the year so far or a single month. On a phone it shows as simple bars and a list.
- New: four tiles at the top of the Dashboard: net worth, this month's spending against the budget, what's left on the mortgage, and the top goal.
- New: a Cash flow page in the sidebar with the full chart. Tap any part to see its categories and open their transactions.
- Paychecks without a pay stub are estimated from the nearest stub, and marked as estimated.

## 1.1.1

- Uploads no longer slow down the rest of the site while a PDF is being read.
- If reading a PDF stalls, the site tries once more; a stall now counts as temporary, so the Mac auto-upload retries the file later instead of giving up on it.
- Fixed an occasional error when several pages renewed the same sign-in at the same moment.

## 1.1.0

Security update. Everyone is signed out once and signs in again.

- Sign-in: sessions last 7 days and renew while you use the site. Log out now ends the session on the server, and People has "Your devices" with "Sign out all devices". Admins can sign out another person.
- Password guessing is slowed per device instead of locking the account, so nobody can lock you out. Unknown usernames and wrong passwords get the same answer.
- Browser protection: the site sends standard security headers, financial data is never cached by the browser, and the API documentation pages are off.
- Logs: links with secret tokens (such as the calendar feed) are no longer written to the add-on log, and database errors no longer show data.
- Uploads: a newer PDF reader runs each PDF in a separate, limited process; every upload has a size cap; spreadsheets are checked before opening; the Social Security XML reader refuses unsafe files.

## 1.0.8

- Faster pages on the Pi: reports add up totals in the database instead of reading every transaction, balances read only the columns they need, the Dashboard's parallel requests share work and keep their database connections open, and a new database index speeds up card totals.
- The add-on log now shows a request-timing summary every 15 minutes, with time spent in the database, to guide the next speed-ups.

## 1.0.7

- New colours to match the crest: a navy-to-purple sidebar, indigo links and buttons, and a lavender marker on the page you're on. Dark mode has its own matching navy colours. Green, red and amber still mean good, problem and warning.

## 1.0.6

- New look: a household crest (a W on a navy-to-purple shield) in the sidebar, as the browser tab icon and as the home-screen icon.
- Banners: "Live Like No One Else" on the Dashboard and "Road to a Million" on Goals.

## 1.0.5

- Faster first visit to each page: the site downloads the other pages in the background while you're idle, so a click doesn't wait for a download.
- Without a password set, pages no longer re-check the sign-in setting on every click.

## 1.0.4

- Pay: PSRS (Missouri teacher pension) benefit statements are read like pay stubs: gross benefit, tax withheld and the deposit. The Mac auto-upload picks up the statement from Downloads.
- Tax folder: Form 1099-R is read (gross, taxable amount, tax withheld, distribution code). A PSRS pension now expects its own 1099-R instead of a W-2.
- Retirement: pensions can have a yearly cost-of-living raise (with the date of the first raise) and a survivor share. A PSRS pension found from its deposits uses the gross benefit from the latest statement.

## 1.0.3

- Faster clicks: the reminders count in the sidebar is no longer re-checked on every page change. It refreshes only when something changed or every few minutes, and the server keeps the answer ready instead of rebuilding it each time.
- Behind the scenes: the site now measures how long each page's data takes to load, so the slowest pages can be sped up next.

## 1.0.2

- Pay: the chart now shows pay by month (12 bars) instead of one bar per paycheck: take-home, taxes, and 401(k)/HSA/pension/benefits, added up across everyone's paychecks. Hover a month to see each employer's part.
- The Mac auto-upload connects over IPv4, so files no longer get stuck when the Mac looks up the Pi by its IPv6 address.

## 1.0.1

- Pay: school-district "Wage Statement" pay stubs (the Employee Access PDF) are read like the other pay stubs: pay period, gross and net, taxes, pension contribution and benefits, and year to date. Each is matched to its paycheck deposit. The Mac auto-upload picks them up from Downloads.

## 1.0.0

Version 1.0: every part of the plan is built, and the books have been audited.

- Every past month is signed off; bank transactions, EveryDollar and account balances agree.
- Includes the Budget "Differs from EveryDollar" fix (0.60.2): it now compares with EveryDollar's own transactions.
- Next: a speed pass on page clicks, then a full security review.

## 0.60.2

- Budget: "Differs from EveryDollar" now compares with EveryDollar's own transactions for the month, so it only appears when the two really disagree (for example a transaction entered twice in EveryDollar).

## 0.60.1

- Fixed: on pages with tabs (Dashboard, Net worth, Budget, Pay and others), the first tab didn't take you back once you were on another tab.

## 0.60.0

- Retirement: the projection chart now marks when the house is paid off and when each income starts (pensions, Social Security).
- Retirement: change a pension's start age right from the Pensions list.
- Retirement: pick each person's Social Security start age (62 to 70) from the plan; with an ssa.gov statement loaded, each age shows its monthly amount and the projection uses it.

## 0.59.4

- Retirement: "Income in retirement" now lists each income with whose it is and when it starts (for example Social Security from 67, a pension already being paid), and totals the first year everything is being paid. A note covers the years before that.

## 0.59.3

- Fixed: the "Interest charged" reminder fired for a purchase with "fee" in the merchant's name. It now only looks at charges the card issuer marks as interest or a fee.

## 0.59.2

- Reminders are quieter: no more "Pay <bill>" heads-ups before a due date. A bill, including the mortgage, only shows up once it's 7 days past due with no payment found, since most bills are automatic and payments take a few days to post.
- No more "Net pay changed" reminders; the Pay page still shows changes.
- A paycheck or payment that arrives up to a week early (for example before a holiday) now counts for its date instead of showing as missing.
- Reminders page: a "Show only what's pending" switch hides the ones that are done.

## 0.59.1

- Retirement: the Pensions list now includes pension income found in your deposits or added by hand, with whose it is and whether it's already being paid. Each pension is still counted once.

## 0.59.0

- Retirement: other retirement income. Pensions the app sees being deposited (like a teacher's pension) are added automatically as already being paid, and you can add more by hand with a start age and whose it is.
- Retirement: the mortgage now follows its payoff date from Debt and goals, including any extra-payment plan. Principal and interest count until then and stop after; taxes and insurance continue.
- Retirement: tick the spending categories that stop in retirement, and the suggested yearly spending drops by their last 12 months.

## 0.58.0

- Retirement: load your Social Security statement from ssa.gov (the XML download) on the Retirement page, or drop it in Downloads for the Mac auto-upload. It fills in that person's birth year and monthly Social Security estimate, and shows the estimates from age 62 to 70. Changing the start age uses the statement's figure for that age.
- Only the birth year and the estimates are kept: not the file, your name, your Social Security number or your earnings history.

## 0.57.0

- EveryDollar reminder: when EveryDollar's data in the app is 3 or more days old and your bank has 5 or more newer transactions, you get a "Download this month's EveryDollar file" reminder. Budget and Transactions show a line saying how far behind it is. Early in a month, they also ask for last month's final file.
- Home Assistant gets a new sensor with how many days EveryDollar's data is behind (a number only), for a phone alert.

## 0.56.1

- Transactions: a note you wrote on a bank row because EveryDollar didn't have it yet now steps aside when a later EveryDollar file brings the same transaction, and the two match on their own. Your note is kept and comes back if that EveryDollar row goes away.

## 0.56.0

- Credit cards are now counted when you pay them, like EveryDollar does (from October 2025). Card purchases become "Card purchase": they don't count as spending and never need a category or a note. The card payment from checking counts instead, under the category (or split) it carries.
- Months before October 2025 are unchanged.
- New reminders: "Interest charged" when a card shows an interest or fee charge, and "Balance carried" when a card still owes part of its statement after the due date (needs the card's close and due days on Accounts).

## 0.55.1

- Transactions: rows that need a note (no match, a different amount, or a transfer with no other side) now have a note box right under them. Type why and press Enter; no need to open the row first.
- Chase transfers between your checking and savings ("Online Transfer to/from CHK or SAV") explain themselves, so they no longer need attention when the other half isn't in the app.

## 0.55.0

- Credit: upload your Experian or myFICO credit report (PDF) on the Credit page, or drop it in Downloads for the Mac auto-upload. The app reads your FICO score, each account's opened date and limit, and hard inquiries, and logs a report check. It fills in opened dates and card limits you haven't entered (it never changes ones you typed) and lists anything it couldn't match.
- The PDF itself isn't kept, and neither are names, addresses, birth year, employers or account numbers.

## 0.54.2

- Transactions: Explain now works on every row. A transfer with no other side (for example, money moved to open a new bank) stops needing attention once you explain it, including in months without EveryDollar data and in accounts EveryDollar doesn't track. The row shows your note.

## 0.54.1

- Transactions: months with no EveryDollar data can now be signed off once nothing needs attention. The month bar says only the bank side was checked.
- When Sign off is greyed out because rows still need attention, the month bar now says so.

## 0.54.0

- New Retirement page (under Wealth) that shows whether you're on track, in today's dollars:
  - Your plan: retirement age, each person's birth year and Social Security estimate, and yearly spending in retirement. The spending figure is suggested from the last 12 months without the mortgage, and the monthly contribution from your pay stubs; you can change either.
  - On track: how much you'll need, what you're projected to have at retirement (low, typical and high), and how much more to save each month if you're short.
  - What if: sliders for retirement age, monthly contribution, employer match and return.
  - Balance trend (what you put in versus growth), and income in retirement from withdrawals, Social Security and pensions.
- Accounts can be switched in or out of retirement savings; the 401(k) and HSA count by default.
- Retirement also shows on the Goals page.

## 0.52.1

- New transaction kind "Investment" for activity inside retirement, HSA and brokerage accounts: payroll contributions, fund buys and sales, and reinvested dividends. Like transfers, these aren't counted as spending or income.
- The audit no longer asks for an "other side" on these rows ("Transfer with no other side"); it marks them explained. Existing rows in those accounts switch over automatically, and medical purchases paid from an HSA stay spending.

## 0.52.0

- New Credit page (under Wealth) that brings together what affects your credit:
  - Scores: add each score with its type and source, and see the trend.
  - Utilization: each card and all cards together, now and at each past statement close.
  - On-time payments: a month-by-month record for each card and the mortgage, flagging anything late or missed, with your on-time streak.
  - Accounts: the age of each card and loan, the average age, and any limit changes.
  - Credit reports: when you're next due to check your free reports, and a log of each check.
  - Freezes and inquiries: freeze status at Equifax, Experian and TransUnion, and a log of hard inquiries.
- Accounts: cards and loans take the date they were opened.
- New reminder to check your free credit reports every 4 months. The "Pay down" card reminder now opens the Credit page.

## 0.51.0

- Credit cards: each card on Accounts shows how much of its limit is in use and when its statement closes, plus an overall figure for all cards.
- The Chase card's limit comes from Plaid automatically; for other cards, type the limit in once. Each card also takes its statement close day and payment due day ("Last day" for cards that close at month end).
- New reminder: when a card is above 30% of its limit in the 5 days before its statement closes, you're reminded to pay it down, since the balance at closing is what reaches the credit bureaus.

## 0.50.1

- Budget: each category and group now shows Planned, Spent (Received for income) and Remaining side by side, instead of a drop-down to switch between them.
- Budget: a note under "Sync with EveryDollar" says when EveryDollar files were last loaded, from the page or from the Mac, and what changed: transactions categorized, categories added, categories you had set that EveryDollar replaced, and how many are still without a category.

## 0.50.0

- A new Budget page laid out like EveryDollar: one card per group with Planned and Remaining (switch to Spent, or Received for income) and a bar under each category, plus "left to budget" at the top. Step between months with the arrows.
- A Transactions panel on the Budget page with New, Categorized and Pending tabs and a search box. Drag a transaction onto a category to set it (Undo is right there), or use Categorize on a phone or keyboard. When EveryDollar has a likely match, Accept applies it.
- EveryDollar sync on the Budget page: drop in EveryDollar's transactions file and BudgetItems file and press Sync. It updates the plan and the categories and lists what changed.
- EveryDollar categories the app didn't have yet (for example under Investments) are now created on sync, so their transactions get a category too. Placeholder items are skipped.
- When EveryDollar has the same purchase at a slightly different amount or date (a tip, a changed pending amount), its category is copied if there's no doubt about the match; otherwise it shows as a suggestion.
- EveryDollar now has the final word: a newer EveryDollar file replaces a category you set by hand earlier, and the sync lists each one it changed. A category you set after the latest EveryDollar file stays.

## 0.49.1

- Fixed: links from the Dashboard (the Income and Spending tiles, months, categories and Uncategorized) now open Transactions with the same date range and only income or only spending, so the list adds up to the number you clicked. A line above the list shows what it's filtered to, with Clear.
- Faster: those lists only check the months in the range, instead of every month.

## 0.49.0

- A simpler sidebar: 11 pages in three groups (Everyday, Wealth, Setup). Related pages are now tabs on one page: Net worth and Balance sheet together with Assets and Investments; Debt and Goals; Pay, Tax folder and Documents; Accounts, Connections and Import; Categories and Rules; Budget and Balancing; Calendar and Recurring; Dashboard and Reminders.
- Old links and bookmarks still work and open the right tab.

## 0.48.0

- The Transactions page is now the place to check and fix everything: one search box (payee, category, note or amount), filters for month, account, source and category, and a "Needs attention" view.
- Every row shows where it came from and whether it matches EveryDollar. Rows that don't add up are flagged in plain words, and a Fix panel on each row links it to the right EveryDollar row, explains it, sets the category, splits it, marks it a transfer, or adds it to the calendar.
- Month sign-off moved here, and the Audit page is retired (old links open Transactions' "Needs attention" view).

## 0.47.0

- Calendar in Home Assistant: a private calendar link (People page) lets Home Assistant's Remote Calendar show your bills and paychecks, with their dates, amounts and whether each was paid.
- Pensions: each connection sync now saves the pension's estimated monthly benefit, so the pension list on Net worth and Balance sheet is no longer empty.

## 0.46.0

- Bills we found: the Calendar page now looks back over your history, month by month, and lists the regular bills it finds, with how often they come, the usual day and the amount to expect. Add one as a bill, edit it first, or dismiss it.
- Bills whose payee text changes can be matched by their category instead.
- New schedule: every 4 weeks.

## 0.45.0

- House address in separate fields: street, city, state and ZIP.
- A "Look up" button finds the house in the county appraisal data and fills in the county Property ID and city, and offers the county's market value as a first value.
- Clearer error messages on the Assets page when something in the form doesn't fit.

## 0.44.0

- Monthly restore test: once a month the add-on loads its newest backup into a separate scratch database and checks it against the live data. The result shows in the Backups card on the People page, with a "Run restore test" button, and a reminder appears if it fails.
- Home Assistant sensors: the add-on reports three harmless values to Home Assistant (last backup time, restore test result, number of reminders due), never balances or names. Home Assistant will ask you to allow the add-on to use its API.
- The archive-opening script now writes the opened copy to a private temporary folder by default, never next to the archive in iCloud Drive.

## 0.43.0

- Recovery key: set up a recovery key on the People page. It is shown once, for your password manager; the add-on keeps only the lock, never the key.
- Monthly archive: once a month the add-on makes a finance-only archive locked with that key, so neither the Pi nor a Home Assistant backup can open it. You can also make one at any time.
- The Mac uploader downloads each new archive once a day into iCloud Drive → Finance Archive (configurable), and a script in the repo opens an archive with the recovery key.
- A reminder appears until the recovery key is set up and confirmed.

## 0.42.0

- Nightly backups: the finance database is now backed up, encrypted, every night at 2:45 am. The add-on keeps two weeks of daily backups, one per month for a year, and one per year. Home Assistant backups include them.
- A Backups section on the People page shows the last backup, how many are kept and when the next one runs, with a "Back up now" button.
- A reminder appears if the nightly backup hasn't run for 36 hours.

## 0.41.0

- Tax tags: mark categories as charitable giving or medical on the Categories page, and override the tag on any single transaction.
- Year-end summary: a new tab on the Tax folder page gathers the year's W-2 income, interest, mortgage interest and property tax, HSA contributions and withdrawals, giving and medical spending, and any forms still missing. Print it or download a CSV for your tax preparer. It organizes your numbers; it is not tax advice.

## 0.40.0

- Tax forms are read automatically: the mortgage 1098, Apple Savings' 1099-INT, Fidelity's HSA 1099-SA and 5498-SA, and the employer's 1095-C (kept for your records), alongside W-2s. Only the last four digits of any ID or account number are kept, and every file is encrypted.
- New Tax folder page: each year's checklist of the forms to expect from your accounts, which have arrived, their key figures, a Confirm button, and anything that looks off. Add any other form you expect, such as a spouse's W-2.
- Reminders from late January until each expected form arrives, and when a form needs a look. The Mac uploader recognizes these forms' file names.

## 0.39.0

- Stored documents (statements, pay stubs, W-2s) and files waiting in the upload inbox are now encrypted on disk. Existing files are encrypted automatically on the first start, each one checked before the unencrypted copy is removed. Documents open exactly as before.
- The encryption key lives in the add-on's private data folder and is included in Home Assistant backups. If it were lost, the PDFs couldn't be opened, but the figures already read from them stay. A warning appears if any file is left unencrypted or the key goes missing.

## 0.38.0

- Automatic house value: with a RentCast API key in the Configuration tab (rentcast_api_key, optional), the house value updates itself once a month with a low–high range; at most 45 checks a month. A Check now button is on the Assets page.
- Once a year the county's appraised value is added from Collin County's public appraisal data as a check. Add the county account number to the house for an exact match.
- A value that changes by more than 10% waits for you to keep or ignore it, and doesn't count until you do.

## 0.37.0

- New Assets page: add your house, vehicles and anything else you own, with a dated value history and where each value came from (Zillow, Redfin, Kelley Blue Book links included). Link the house to the mortgage to see your equity.
- Net worth, the Balance sheet and the Forecast now include these values, and show net worth both with and without the house. The Forecast holds them at their latest value, with no appreciation assumed.
- Reminders to update the home value monthly, vehicle values each quarter, and other assets yearly.

## 0.36.0

- Pay stubs and W-2s: AT&T payslips and W-2s are read automatically (drop them in Downloads, or add them on the Documents page). Only the last four digits of a Social Security number are kept.
- New Pay page: each paycheck from gross to net, taxes, 401(k) and HSA savings, your savings rate, gaps where a pay stub is missing, and each W-2 checked against your pay stubs.
- Each pay stub is matched to its bank deposit. The Calendar and Forecast use your latest regular net pay, and reminders tell you when net pay changes or a paycheck arrived without a pay stub.

## 0.35.0

- New Balancing page: at the end of each month it works out the transfers that bring each account back in line with the funds it holds (each fund's balance, next month's funding for funds kept in savings, and a cushion you set for checking), for example "Move $500.00 from checking to savings". Copy each transfer, make it at the bank, and it's marked made when the next import shows it.
- A month is provisional until its files are loaded and the audit is signed off, and balanced once every account is within $1 of its target. Extra money left in checking is fine.
- A "Balance <month>" reminder appears from the 1st until the month is balanced; savings-to-checking reminders say when the balancing already covers them.

## 0.34.0

- New Forecast page: the next 12 months (or 6 or 24) of money in and out, each account's balance and your net worth, with a low–high range, warnings before an account would drop below your low-balance amount, and a short explanation of how it's worked out. Each month's forecast is saved so it can be compared with what actually happened.
- The forecast uses your Calendar bills, your paychecks, each category's last 12 months adjusted for the time of year, your mortgage plan, and the monthly amounts you move into savings for goals and funds. It doesn't count on bonuses or market growth.
- Calendar: paychecks are now found from your deposits. Add each with one click under "Paychecks we found", or adjust it first.

## 0.33.0

- New Calendar page: your bills and paychecks for the month on their dates, each marked expected, paid, late or different amount. Bills come from the recurring charges you confirmed, and you can add your own (fixed or averaged amount, how often, account, autopay).
- Paychecks aren't detected automatically yet: add them on the Calendar page so income shows up.
- Projected balance for each account through next month, with the lowest point before the next paycheck and a warning when it would fall below your low-balance amount (you can change it on the page).
- Reminders for bills due in the next three days that aren't on autopay, and for bills or paychecks that look late. The dashboard has an Upcoming bills card.

## 0.32.0

- Faster: the Rules page and saving a rule now take under a second instead of many seconds, and the Audit, Reminders, Net worth, Balance sheet, Investments, Documents and Goals pages load faster. Nothing they show has changed.
- Larger pages of data are sent compressed, and any request that takes more than a second is noted in the add-on log so slow spots are easy to find.

## 0.31.0

- Split transactions: one purchase can now be shared between several categories. Use "Split" on the Transactions page; the editor shows how much is left to assign. Budget, trends, the dashboard and the other reports count each part in its own category. Loan payments stay whole.
- Purchases you split in EveryDollar are now copied across automatically, and the Audit page counts them as matched. Splits you make yourself are never changed.

## 0.30.0

- Budget page: the month in progress now shows how each category is tracking: spent so far, what's left, a marker for where you'd expect to be by today, and a status (on pace, ahead of pace, under pace, overspent, or not budgeted). Funds show what's remaining. Finished months look as before.

## 0.29.0

- EveryDollar categories now come out the same whatever order files arrive in: bank and Plaid transactions that arrive after an EveryDollar export are matched to it too.
- When several bank charges could match an EveryDollar row, the one with the same payee wins. A new rule is only learned after two agreeing matches, and your own category edits never change the learned rules.

## 0.28.0

- Documents: the site now reads Fidelity monthly investment reports (for example the HSA) and NetBenefits "Statement Details" pages (for example a 401(k), for any date range). Each one adds real account values for its start and end dates, so the Investments page can show real growth for past months. The Mac uploader sends these files automatically.
- Fixed: for accounts other than an HSA, the difference between Plaid's balance and its list of holdings is now labeled "Not yet itemized by Plaid" instead of being counted as cash.

## 0.27.0

- Fixed: Fidelity accounts synced through Plaid are now valued at the account balance Fidelity reports. Money Plaid doesn't list as a holding (such as an HSA's money-market cash) shows as a "Cash and other" line instead of being left out.
- Investments page: months before the site's first real value are marked as estimates and drawn dashed. Growth and returns for a period without a real starting value say "not enough data yet" instead of showing a misleading number. A new month-by-month table shows each month's change, money put in and growth.

## 0.26.0

- Accounts page: a new "Other data" section shows when EveryDollar transactions, the EveryDollar budget and mortgage statements were last loaded, and how recent their data is.
- Connections: when you link a bank account through Plaid, the site now suggests an account you already have for the same bank and type, and warns before adding a new one, so the same money isn't counted twice.

## 0.25.0

- New Investments page: what your investments are worth, how much of the change was money you put in and how much was market growth, and the return for this year, the last 12 months or since the start (money added during the period doesn't inflate the return).
- A chart of value against money put in, allocation by holding type, a table by account, and your largest holdings.

## 0.24.0

- New Balance sheet page: everything you own and owe on any date, grouped into cash, investments, loans and cards, with subtotals and net worth, compared with an earlier date (a year earlier by default). Its numbers match the Net worth page. Pensions are listed separately as a monthly benefit.

## 0.23.0

- New Goals page. Turn any savings fund into a goal with a target amount and date, and see how much is saved, the percent done, how much is needed each month versus what you budget, the projected finish date, and whether you're on track.
- Each goal has a chart of what's saved, the path to the target, and where your current rate leads. Reorder goals to set priorities.

## 0.22.0

- Debt page: a payoff chart showing the original schedule, your actual balance and your plan, with today marked.
- What-if: try an extra amount each month or one-time lump sums and see the new payoff date, months saved and interest saved. Save a plan to make it the page's default.
- Pay down or invest: set an expected return and see, side by side, what you'd have if you put the extra toward the mortgage versus investing it instead.
- New reminder: if a mortgage payment hasn't shown up 5 days after it's due, the Reminders page says so.

## 0.21.0

- New Debt page. Enter your mortgage's loan details once (from the closing disclosure) and see the balance, rate, payment, months left, payoff date and interest left, plus how far ahead of the original schedule your extra payments put you. Escrow is shown beside the payment but kept out of the payoff math.
- Full amortization table, from today or from the start of the loan, with a CSV download.
- The page warns when the saved rate or payment doesn't match the latest mortgage statement.

## 0.20.0

- New on the dashboard: Top variable expenses. Your biggest spending categories and payees for a month, compared with the month before and with your 12-month average. Recurring bills, transfers and card payments are left out.
- Audit: "Amount differs" now only pairs rows whose amounts are close (within $25 or 25%) and whose payee really matches, so unrelated rows that share a word like "Apple" or "Payment" are no longer paired.

## 0.19.0

- Audit: EveryDollar investment rows (HSA, 401k) and rows with no account can't be matched to a bank row, so they're now listed under a collapsed "Not checked" section instead of counting as items that need a look.
- Audit: the current month is marked "In progress", since the bank and EveryDollar are still filling it in. The page now opens on the oldest finished month with work left.

## 0.18.1

- Fixed: loading the Excel history again from a re-saved copy of the workbook now says it's already loaded, instead of failing with an error.

## 0.18.0

- Reminders can now be yearly. The first one: "Check whether Apple Card can sync automatically", due every July 1, with what to look at. Mark it done once checked.

## 0.17.0

- Documents page (Books): mortgage statement PDFs are kept on the Pi and read automatically. Each statement adds the mortgage balance to Net worth, and a Mortgage table shows principal, interest and escrow paid, extra principal and the escrow balance, with this year's totals. The first statement creates the mortgage account.
- The Mac uploader sends mortgage statement PDFs from Downloads too.
- Pensions: a new pension account type. A pension's amount is its estimated monthly benefit, so it is no longer added to Net worth; Net worth lists it separately ("$X/month from age N"). Set the starting age on Accounts. Plaid pension accounts switch to this type on their own.

## 0.16.0

- Accounts: a new Updated column shows when each account last got new data, either a Plaid sync or an import (from the Import page or the Mac), or "Never". When an account has both, hovering shows the other one.

## 0.15.0

- Fixed: some Fidelity 401(k) contributions were skipped because the database treated two different Plaid IDs as the same when they differed only in upper or lower case. Plaid IDs are now compared exactly, and the next Fidelity sync saves the missing ones.
- Connections: an "Add account" button at the end of each row that doesn't feed an account yet, instead of a choice in the list.
- Connections: "Syncing…" shows only on the connection that is syncing, and never on one whose last sync failed.

## 0.14.1

- Fixed: a Fidelity sync could fail with "Saving balances or investments failed" when one investment transaction clashed with a row already saved. That row is now skipped (and noted in the add-on log) and the rest of the sync saves.
- "New account from this" names the account after Plaid's description of it instead of a generic "Investment".

## 0.14.0

- Connections: "New account from this" in the Feeds list adds a site account for a bank or retirement account that doesn't have one yet (name, type and last 4 digits come from Plaid) and starts feeding it right away.
- Fixed: a sync could stay on "Syncing…" forever if Plaid never answered a request, and any change on Connections then failed. Each request to Plaid now gives up after 2 minutes, and the next sync tries again.

## 0.13.2

- Fixed: removing a bank connection, or choosing its accounts, could fail if a sync was running at that moment. It now waits for the sync to finish.

## 0.13.1

- Fixed: connecting a bank failed with "client_user_id should not contain sensitive information" when the signed-in username was an email address.
- Plaid keys pasted with a stray space or line break now work.
- The Mac uploader sends through the Mac's built-in curl, which accepts the home certificate.

## 0.13.0

- Statements upload themselves from the Mac: Apple Card, Apple Savings, EveryDollar, Chase and Fidelity exports saved to Downloads are sent to the site and moved to Downloads/Imported. Install it once with mac/install.sh (see mac/README.md).
- Clean files import on their own. A file that needs a look (skipped rows, unknown account) waits in "Waiting for review" on the Import page, with Import, Open in importer and Discard.
- Upload tokens on the People page (admins): the Mac's key, which can only upload files and can be revoked at any time.

## 0.12.1

- Fixed: after an update, a Finance tab that was already open could stop loading pages. It now reloads itself onto the new version.
- Release notes (this file) now show in Home Assistant.

## 0.12.0

- Plaid for Chase and Fidelity: connect each bank once on the new Connections page (Setup). New transactions, pending charges, balances and Fidelity holdings then arrive every 4 hours, through the same rules and transfer detection as file imports. Plaid starts the day after your last imported file, so nothing is counted twice.
- "Check Plaid connections" reminder, due at once when a bank needs you to sign in again. "Load Chase" and "Load Fidelity" clear themselves once Plaid covers those accounts. Download reminders renamed (Apple Card, Apple Savings, EveryDollar).
- Security: 5 wrong passwords lock a username for 15 minutes (admins can unlock it on People); the database backups taken before each update are encrypted.

## 0.11.0

- HTTPS: the site is served at https://homeassistant.local:8099 with its own home certificate. Trust it once per device (see the add-on README).

## 0.10.0

- The database password moves out of the Configuration tab into the add-on's own secrets file. The People page tells admins when to clear the field.

## 0.9.1

- Fixed: adding a person failed with a confusing error when the username had a space. Spaces around it are now trimmed and the rule is explained.

## 0.9.0

- New look with a sidebar instead of top tabs.
- Pages keep their place and keep working while you visit other pages.
- Everyone signs in with their own username and password; admins manage people on the new People page.
- Budget page: EveryDollar's plan against what was actually spent and received, from its BudgetItems export.

## 0.7.0

- Audit page: EveryDollar transactions matched against the bank and card files, month by month, with sign-off.
- Reminders page: monthly data loads that clear themselves when the data arrives, including money owed from savings to checking.

## 0.6.0

- Net worth page with a trend over time.
- Recurring page: subscriptions and bills found automatically, to confirm or dismiss.
- Fidelity positions files for investment balances and holdings.

## 0.5.0

- Dashboard: income against spending, top categories, trends and payees.

## 0.4.1

- Import several files at once, with progress; one Fidelity file loads all its accounts in one pass.

## 0.4.0

- Importers for Chase credit card, Apple Card, Apple Savings and Fidelity.

## 0.3.1

- EveryDollar category names; files with a blank account column.

## 0.3.0

- One-time import of the earlier Excel history.

## 0.2.1

- Edit accounts; categories matched to accounts by the last 4 digits.

## 0.2.0

- Categories, rules and transaction kinds (transfers and card payments left out of totals).

## 0.1.0

- Import pipeline: Chase checking and savings files, duplicate detection, import log with undo.

## 0.0.1

- First version: the add-on runs and connects to MariaDB.
