# Hebrew Date Picker for Qlik Sense

<div dir="rtl">

**בורר תאריכים עברי ל־Qlik Sense**: לוח שנה בחודשים ובשנים עבריים (תשרי … אלול, אדר א׳ ואדר ב׳ בשנה מעוברת), טווחים מהירים כמו חודש נוכחי ושנה נוכחית לפי הלוח העברי, בחירה לפי חגים והשוואה לאותו חג בשנה שעברה, ובחירה רגילה של Qlik בשדה התאריך העברי שלכם.
חינם לשימוש לא מסחרי. לשימוש מסחרי נדרש רישיון: eligohar85@gmail.com

</div>

A date range picker for a **Hebrew date field** in Qlik Sense, laid out in Hebrew months and years.
Free for noncommercial use. Commercial use requires a license (see [License](#license)).

**[⬇ Download the latest version](https://github.com/EliGohar85/qlik-hebrew-date-picker/releases/latest)**: the file `hebrew-date-picker-<version>.zip` under *Assets*.

| Pick a range | Pick a holiday, in any year | Jump to a month or year | Your own colors, 2 months |
|---|---|---|---|
| ![Range](img/range.png) | ![Holidays](img/holidays.png) | ![Month chooser](img/chooser.png) | ![Custom colors](img/colors.png) |

## Features
- Hebrew months and years, leap years included. Calendar math is built in (no external libraries) and was checked day by day against the ICU Hebrew calendar for 1990–2060.
- Reads field values such as `א׳ טבת תשפ״ה`. It accepts geresh/gershayim or plain quotes, the ה׳ year prefix, a ב prefix, and the spellings חשון/מרחשוון, אדר א׳/ב׳.
- Also works with a dual field whose number is a date, or with an optional Gregorian date expression.
- Date range or single date, 1 or 2 months side by side.
- Quick ranges: היום, אתמול, 7/30 ימים אחרונים, חודש נוכחי/קודם, שנה נוכחית/קודמת (Hebrew months and years). They can be relative to today or to the last date in the data. A range with no data is greyed out, and the active range is highlighted.
- **Holidays** (tab חגים): ראש השנה, יום כיפור, סוכות, חנוכה, ט״ו בשבט, פורים, פסח, שבועות. One click selects the latest one, and the other years in your data appear below it. Israel or diaspora length, with optional days before and after the holiday.
- **Same period last year:** the same holiday (or the same Hebrew dates) one Hebrew year earlier is shown under the calendar, and its start and end dates can be written to two variables for your measures.
- Click the month title to jump to any month or year.
- A compact box text, for example `א׳ – י׳ כסלו תשפ״ז`, `חשוון תשפ״ז` or `שנת תשפ״ו`.
- Every label can be edited (an empty label hides that quick range). Colors, underline, border, corner radius and font are in **Appearance**.

## Install
1. Upload the zip `hebrew-date-picker-<version>.zip` as it is, without unpacking it (Qlik Cloud: Management Console → Extensions; client-managed: QMC → Extensions).
2. In a sheet, drag **Hebrew Date Picker** from Custom objects.
3. Set **Field** to your Hebrew date field (default `תאריך עברי`).
   If the picker cannot read the text, fill in **Gregorian date expression**, for example `=Only({1} Date)`.

## The Hebrew date field (תאריך עברי)

The picker needs **one field with one value per day**, for example `א׳ טבת תשפ״ה`. Each value is linked to the right calendar day in one of three ways. The picker tries them in this order:

| # | How | When to use it |
|---|---|---|
| 1 | **Gregorian date expression** (property *Field → Gregorian date expression*), e.g. `=Only({1} Date)` | The text has an unusual format the picker can't read, and the field is linked to a Gregorian date field in your data model |
| 2 | **Dual field**: the text is the Hebrew date and the number is the Gregorian date | **Recommended.** Fastest and always correct |
| 3 | **Text only**: the picker reads the Hebrew text itself | Works with no changes if the text follows the format below |

### Recommended: load it as a dual
In the load script where you build your calendar (one row per date), combine the Hebrew text from your source with the Gregorian date:

```
Dual([HebrewDateText], [Date]) as [תאריך עברי]
```

`[HebrewDateText]` is the Hebrew date as text from your source system, and `[Date]` is the Gregorian date of the same day. The field then shows `א׳ טבת תשפ״ה` but holds the number of 01/01/2025, so the picker doesn't need to read the text at all.

### Text format the picker can read
`day  month  year`, separated by spaces (or `-` `/` `.` `,`):

| Part | Accepted | Examples |
|---|---|---|
| Day | Hebrew letters (1–30) or digits | `א׳`, `ט״ו`, `ט"ו`, `כט`, `15` |
| Month | Hebrew month name, with or without a ב prefix | `תשרי`, `חשוון` / `חשון` / `מרחשוון`, `כסלו`, `טבת`, `בשבט`, `אדר`, `אדר א׳`, `אדר ב׳`, `ניסן`, `אייר`, `סיון` / `סיוון`, `תמוז`, `אב` / `מנחם אב`, `אלול` |
| Year | Hebrew letters, with or without ה׳, or digits | `תשפ״ה`, `ה׳תשפ״ה`, `תשפה`, `5785`, `785` |

- The geresh and gershayim marks (`׳` `״`) can also be typed as plain quotes (`'` `"`), or left out.
- Niqqud (vowel marks) is ignored.
- **אדר in a leap year:** `אדר א׳` is the first Adar. A plain `אדר` in a leap year means **אדר ב׳** (where Purim falls). In a regular year, `אדר`, `אדר א׳` and `אדר ב׳` all mean the one Adar.

Examples that are read correctly:

| Value in the field | Day |
|---|---|
| `א׳ טבת תשפ״ה` | 01/01/2025 |
| `ט"ו בשבט ה'תשפ"ו` | 02/02/2026 |
| `15 חשון 5786` | 06/11/2025 |
| `כ״ט אדר א׳ תשפ״ז` | 08/03/2027 |
| `י"ד אדר תשפ"ז` (leap year → אדר ב׳) | 23/03/2027 |

Values that **cannot** be read:
- No year: `א טבת`.
- English month names: `5 Tevet 5785`.
- A Gregorian date: `2025-01-01`.
- A day that doesn't exist in that year: `ל׳ חשוון תשפ״ו`, because חשוון has only 29 days in 5786.

Use a dual field or the Gregorian date expression for these.

If **no** value can be read, the object shows a message with an example value. If only **some** values can't be read, they are skipped and the browser console shows a warning with an example (`Hebrew Date Picker: N values could not be read…`).

### Other notes
- One value per day is expected. Days that are missing from the field are shown greyed out and can't be selected.
- The order of the values in the field doesn't matter.
- Selections made in the picker are ordinary Qlik selections in this field, so they show in the selection bar and work with bookmarks. A selection in this field made elsewhere (for example a filter pane) shows in the calendar as selected. Selections in other fields, such as the Gregorian date, grey out the excluded days, just as in a filter pane.

## Holidays and the same period last year

**Which year does a holiday button select?** The latest holiday that has already started, counted from today or from the last date in the data (*Quick ranges → Relative to*). The other years appear under the holiday. Only years whose holiday is in your data are listed. The **Holidays** section of the properties has:
- Israel or diaspora: פסח 7 or 8 days, שבועות 1 or 2, סוכות 8 or 9 (including שמיני עצרת).
- Days before and after the holiday, for example 14 days before פסח.
- A label for each holiday. An empty label hides it.

**Same period last year** is the same holiday one Hebrew year earlier. For any other continuous range it is the same Hebrew dates: `א׳ – י׳ כסלו תשפ״ז` → `א׳ – י׳ כסלו תשפ״ו`. אדר of a regular year is compared with אדר ב׳. While a holiday is still running, only the same number of days is compared.

### Use it in a measure
1. Create two variables in the app, for example `vPrevStart` and `vPrevEnd`, and leave them empty.
2. Type their names in *Same period last year → Variable for the start date / end date*.
3. Use them in the measure. `Date` is your Gregorian date field and `Sales` is your own field:

```
If(Len('$(vPrevStart)') > 0,
  Sum({<[תאריך עברי]=, Date={">=$(=Date(vPrevStart))<=$(=Date(vPrevEnd))"}>} Sales))
```

- The variables hold date numbers. `Date()` writes them in your app's date format, which must be the format of the `Date` field.
- Clear every other calendar field your users select in, for example `Year=, Month=`.
- When nothing is selected, or the selected days are not continuous, both variables are empty. Keep the `If(Len(…))`: without it an empty date filter would be ignored and the measure would sum all the data.
- If your data starts in the middle of last year's period, the picker shows "חלקי" with the first date in the data. The variables still hold the full period, so the measure sums only the days that exist.
- The variables are updated by the picker, so it must be on every sheet that uses them.

## License
- **Noncommercial use is free** under the [PolyForm Noncommercial License 1.0.0](LICENSE.md): personal use, study, testing, religious observance, charities, schools, public research and government bodies.
- **Commercial use**, which includes a business using it internally, needs a paid license. See [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md) or contact eligohar85@gmail.com.

## What is in the zip
| File | What |
|---|---|
| `hebrew-date-picker.js` | The extension |
| `hebcal.js` | Hebrew calendar math, parsing and gematria |
| `hebrew-date-picker.qext` | Extension manifest (name, version) |
| `README.md`, `LICENSE.md`, `COMMERCIAL-LICENSE.md` | This guide and the license terms |
