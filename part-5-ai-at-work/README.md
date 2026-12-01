# Part 5: AI at work

Made-up files for practicing everyday office work with Claude. Download a file, then drag it into a chat, or open it and paste its contents.

| File | Use it for |
| --- | --- |
| [october-expenses.csv](october-expenses.csv) | Analyzing a spreadsheet, building a Google Sheet and making a deck. A team's expenses for October 2026, with three problems hidden in it. Opens in Excel, Numbers or Google Sheets. |
| [office-plan-notes.txt](office-plan-notes.txt) | Turning rough notes into a one-page memo |
| [weekly-notes.txt](weekly-notes.txt) | Testing the weekly-update skill |

## Prompts to try

Check the data:

```text
Here's my team's October expense data:
[paste the data, or attach october-expenses.csv]
1. Total the spending by category and by person.
2. List anything that looks wrong or unusual, and say why.
3. Make a bar chart of spending by category.
Calculate with code, so the numbers are exact.
```

Make a spreadsheet you can keep:

```text
Make me an Excel file of this data. Put the data on a tab called Expenses, with the problems you found highlighted in yellow. Add a Summary tab that uses formulas to total spending by category and by person.
```

Build a Google Sheet (needs the Google Drive connector):

```text
Make a Google Sheet called Team budget 2027. List the months January to December down the first column, then add columns for Budget, Actual and Difference. Use formulas for Difference and for a Total row. Fill in sample numbers for January to March.
```

Plan a deck, then make it:

```text
I'm presenting this expense review at our team meeting on Monday, and I have 5 minutes. Suggest an outline for a 5-slide deck: a title slide, the key numbers, the problems we found, what we'll change, and next steps. Don't make the slides yet.
```
```text
Good. Now make the deck from that outline, with a chart of spending by category. Keep each slide to a few words, and put what I should say in the speaker notes.
```

Turn the office notes into a memo:

```text
Turn these rough notes into a one-page memo for all staff, as a Word document. Plain and friendly. Use these headings: What's changing, What you need to do, and Questions.
[paste the notes]
```

Make the weekly-update skill, then test it with weekly-notes.txt:

```text
Help me create a skill called weekly-update.
I'll paste rough notes about my week. Turn them into a status update for my manager with three headings: Done, Next and Need help with.
- Bullet points, under 150 words, plain and upbeat.
- Flag anything that sounds like a risk or a deadline at risk.
- If something in my notes is unclear, ask me before writing.
Package it so I can add it to my skills.
```

## Answer key

Try the prompts first, then check what Claude found.

<details>
<summary>Show the answers</summary>

- The total is $2,575.00: Priya $1,647.00, Leo $588.50 and Maya $339.50.
- By category: Office supplies $1,340.20, Travel $655.05, Meals $308.75, Software $82.00, and $189.00 with no category.
- Problem 1: Maya's $36.10 lunch at Green Leaf Cafe on October 15 is entered twice.
- Problem 2: a $1,250.00 PaperWorks purchase on October 17 is far bigger than every other office supplies charge, which run from $18.95 to $47.85. Check the receipt: it may be a typo. It's also the only reason Office supplies looks like the biggest cost.
- Problem 3: Priya's $189.00 Skyline Hotel charge on October 22 has no category. Leo's Skyline Hotel stay is under Travel, so it probably belongs there too.

</details>
