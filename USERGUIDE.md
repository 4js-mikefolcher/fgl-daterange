# fgldaterange user guide

How to add a date range field to a Genero BDL application, and how to read and write its value
from BDL. Read it again at any time with `fglpkg docs fgldaterange USERGUIDE.md`.

The package ships three more documents:

- [README.md](README.md) is the reference: every style attribute, how the widget is built, the
  libraries it uses, its limits and what has been tested.
- [GBC-SETUP.md](GBC-SETUP.md) lists the steps to add the widget to a GBC customization.
- [CHANGELOG.md](CHANGELOG.md) lists what changed in each version.

Contents: [What you get](#what-you-get) - [Set it up once](#set-it-up-once) -
[A first field](#a-first-field) - [The BDL helper](#the-bdl-helper) -
[Recipes by statement](#recipes-by-statement) - [Using a range](#using-a-range) -
[Format, presets and texts](#format-presets-and-texts) - [What the user can do](#what-the-user-can-do) -
[Troubleshooting](#troubleshooting) - [Limits](#limits)

## What you get

- A field in which the user picks a range in a calendar popup (two calendars and predefined
  ranges such as "Last 30 days") or types it: `11/01/2026 - 11/30/2026`.
- A value that is a JSON string, whatever the display format is:
  `{"startDate":"2026-11-01","endDate":"2026-11-30"}`. A `CONSTRUCT` is the one exception, see
  [CONSTRUCT](#construct).
- `DateRangeHelper`, a BDL module whose record type `tDateRange` holds the two `DATE`s and
  converts to and from that JSON.
- It works in `INPUT`, `INPUT BY NAME`, `DISPLAY`, `DISPLAY ARRAY`, `INPUT ARRAY` and
  `CONSTRUCT`.

What you need: Genero BDL 6 (the helper is built and tested with 6.00.03), and a Genero Browser
Client 6.00.04, 6.00.07, 6.00.09 or 6.00.10 whose customization you can build with Vite. That needs a GBC
project, Node and the `gbc` tool. Only the GBC shows the widget.

## Set it up once

### 1. Install the package

In an application that has a `fglpkg.json`:

```text
fglpkg install fgldaterange
eval "$(fglpkg env)"
```

`fglpkg env` puts the package on `FGLLDPATH`, so a module imports the helper by its package name
(`IMPORT FGL com.fourjs.fgldaterange.DateRangeHelper`), and the build compiles as usual with
`fglcomp -M -Wall -Werror`.

### 2. Add the widget to a GBC customization

fglpkg cannot do this step: a GBC customization is built from source. In short, copy the two
folders of the package's `gbc/` directory into the customization, add one line to its
stylesheet, and build with Vite:

```text
PKG=.fglpkg/packages/fgldaterange/gbc
cp -R $PKG/js/daterange     <gbc-project>/customization/acme/js/
cp -R $PKG/vendor/daterange <gbc-project>/customization/acme/vendor/
```

```scss
// customization/acme/sass/customization.scss
@import "../js/daterange/DateRangeWidget";
```

```text
gbc build --customization customization/acme --vite
```

[GBC-SETUP.md](GBC-SETUP.md) explains each step and where a global install puts the files. Two
rules matter:

- **Vite only.** Without `--vite` the build pastes the ES modules of the widget into one plain
  script, and the whole GBC fails to load.
- **Keep the two folders in their place** (`js/daterange` and `vendor/daterange`): the widget
  finds its libraries at `../../vendor/daterange`.

The customization holds a copy of the widget. After a new version of the package, delete the
customization's old `js/daterange` and `vendor/daterange` folders, copy the new ones, and
rebuild. Do not copy over the old folders: a file that a new version renames or drops stays
behind. Version 0.1.0 had `DateRangeWidget.tpl.html`, which later versions replace by
`DateRangeWidget.template.html`, and a leftover `.tpl.html` registers the template twice.

Then select the customization for the application: `<GBC>acme</GBC>` inside `<UA_OUTPUT>` in the
application's `.xcf`, or `?gbc=acme` in the URL.

### 3. Add the styles to the application

The widget is switched on by a 4ST style, as TagEdit is. Add these `Style` elements to the
application's own `.4st`:

```xml
<StyleList>
  <!-- INPUT, INPUT ARRAY, DISPLAY and tables: an EDIT -->
  <Style name="Edit.dateRange">
    <StyleAttribute name="customWidget" value="dateRange" />
  </Style>
  <!-- a LABEL that shows a range -->
  <Style name="Label.dateRange">
    <StyleAttribute name="customWidget" value="dateRange" />
  </Style>
  <!-- CONSTRUCT: the format must be the DBDATE format of the program (MDY4/ here) -->
  <Style name="Edit.dateRangeConstruct">
    <StyleAttribute name="customWidget" value="dateRange" />
    <StyleAttribute name="dateRangeFormat" value="MM/DD/YYYY" />
  </Style>
</StyleList>
```

Load the file when the program starts, with the `.4st` on `FGLRESOURCEPATH`:
`CALL ui.Interface.loadStyles("MyApp")` loads `MyApp.4st`. A form field then names the style
without the element type: `STYLE = "dateRange"` selects `Edit.dateRange` for an EDIT and
`Label.dateRange` for a LABEL.

To check that the widget loaded, open the application in the browser with the console open: there
should be no error, a field with the style opens a calendar popup when you click it, and a
field without the style is a plain edit.

## A first field

A form with one date range field, `Period.per`:

```per
LAYOUT (TEXT = "Period")
  VBOX
    GRID
    {
     Period  [cPeriod                    ]
    }
    END
  END
END

ATTRIBUTES
  EDIT cPeriod = FORMONLY.period TYPE VARCHAR, STYLE = "dateRange", SCROLL;
END
```

A controller that asks for a period, `PeriodController.4gl`:

```4gl
IMPORT FGL com.fourjs.fgldaterange.DateRangeHelper

#+ Asks the user for a period. Returns TRUE and the range, or FALSE when the user cancels.
PUBLIC FUNCTION askPeriod(startRange DateRangeHelper.tDateRange) RETURNS (BOOLEAN, DateRangeHelper.tDateRange)
   VAR chosen DateRangeHelper.tDateRange
   VAR periodText STRING
   LET periodText = startRange.serialize()
   OPEN WINDOW wPeriod WITH FORM "Period"
      ATTRIBUTES(TEXT = "Period", STYLE = "dialog")
   LET int_flag = FALSE
   INPUT periodText FROM period ATTRIBUTES(WITHOUT DEFAULTS, UNBUFFERED)
      AFTER INPUT
         IF NOT int_flag THEN
            IF NOT chosen.deserialize(periodText) THEN
               ERROR "Pick a range, or type it as start - end."
               NEXT FIELD period
            END IF
         END IF
   END INPUT
   CLOSE WINDOW wPeriod
   IF int_flag THEN
      CALL chosen.clear()
      RETURN FALSE, chosen
   END IF
   RETURN TRUE, chosen
END FUNCTION
```

What to take from it:

- **The field is an EDIT of type `VARCHAR` with the style, and `SCROLL`.** The program variable
  is a `STRING`.
- **`SCROLL` is required on a field that a dialog edits.** The JSON value is 49 characters.
  Without `SCROLL` the runtime cuts it to the width of the field before the browser receives it,
  so the field shows `{"startDate":"2026-11-01","e`, and the user cannot type more than the
  width.
- **The value is JSON, so the program converts it.** `serialize()` makes the value that the field
  shows, and `deserialize()` reads it back.
- **An empty field is `NULL`.** `deserialize` returns `FALSE` for it, as it does for text that
  is not a range, so this example makes the field required. For an optional field, test
  `periodText IS NULL` first.
- **Text that is not a range reaches the program as typed.** If the user types `next week`, the
  field holds `next week`, and `deserialize` returns `FALSE`. The widget does not stop it:
  the program decides, in `AFTER INPUT` or `AFTER FIELD`.
- Business rules (the period may not start in the past, two periods may not overlap) belong in
  your model, as for any other field. The controller above only checks that the text is a range.

## The BDL helper

`DateRangeHelper` is a leaf module with no user interface: a controller or a model may import
it. The record type `tDateRange` carries the methods, so a program converts the field value
without conversion code:

```4gl
IMPORT FGL com.fourjs.fgldaterange.DateRangeHelper

PRIVATE FUNCTION helperTour(periodText STRING, otherText STRING) RETURNS STRING
   VAR period DateRangeHelper.tDateRange
   VAR other DateRangeHelper.tDateRange
   VAR valid BOOLEAN
   # The field value to a range: TRUE only for a complete range
   LET valid = period.deserialize(periodText)
   IF valid THEN
      MESSAGE SFMT("From %1 to %2, %3 days.", period.startDate, period.endDate, period.days())
   END IF
   # The range of a value, or an empty range, when you do not need to know which
   LET other = DateRangeHelper.parseDateRange(otherText)
   IF period.contains(TODAY) THEN
      MESSAGE "The range includes today."
   END IF
   IF period.overlaps(other) THEN
      MESSAGE "The ranges share a day."
   END IF
   # An empty range, then a range to the field value
   CALL period.clear()
   LET period.startDate = MDY(11, 1, 2026)
   LET period.endDate = MDY(11, 30, 2026)
   RETURN period.serialize()
END FUNCTION
```

| Member | What it does |
| ------ | ------------ |
| `tDateRange` | The record: `startDate DATE` and `endDate DATE`. The member names are the JSON keys. |
| `period.serialize()` | The JSON value of the field. `NULL`, which empties the field, when a date is `NULL`. |
| `period.deserialize(jsonText)` | `TRUE` and the range filled, or `FALSE` and an empty range for a `NULL` value, text that is not JSON, or a missing or non-ISO date. |
| `DateRangeHelper.parseDateRange(jsonText)` | The range, or an empty range. |
| `period.isComplete()` | Both dates are set. |
| `period.clear()` | Both dates `NULL`. |
| `period.days()` | The number of days, both ends included. `NULL` for an incomplete range. |
| `period.contains(checkDate)` | The date is inside the range, both ends included. |
| `period.overlaps(other)` | The two ranges share a day. `FALSE` when either is incomplete. |

Four things that catch people:

- **The dates in the JSON are ISO (`YYYY-MM-DD`), whatever `DBDATE` is.** That is the format
  `util.JSON` reads and writes for a `DATE`. `DBDATE` matters only for a `CONSTRUCT`.
- **A `DATE` declared with `VAR` starts at 1899-12-31, not `NULL`.** A range declared with `VAR`
  holds two real dates until you call `clear()` or `deserialize()`, so `isComplete()` is `TRUE`
  for it.
- **A method that returns a value cannot be called with its result thrown away** (error
  `-6611`). Write `IF period.deserialize(text) THEN` or `LET valid = period.deserialize(text)`.
- **`deserialize` is strict on purpose.** `util.JSON.parse` turns a date it cannot read into
  `NULL` without an error, so the helper checks that both dates arrived.

## Recipes by statement

Each recipe shows the form and the BDL it needs. The forms and the code are small on purpose.

### INPUT and INPUT BY NAME

The recipe above uses `INPUT variable FROM field`. With `INPUT BY NAME`, the member name is the
field name. This one shows the number of days of the range as soon as the user picks or types
one, in a read-only field of the form `Report.per`:

```per
LAYOUT (TEXT = "Report")
  VBOX
    GRID
    {
     Period  [cPeriod                    ]
     Days    [cDays   ]
    }
    END
  END
END

ATTRIBUTES
  EDIT cPeriod = FORMONLY.period TYPE VARCHAR, STYLE = "dateRange", SCROLL;
  EDIT cDays   = FORMONLY.days   TYPE INTEGER, NOENTRY;
END
```

```4gl
IMPORT FGL com.fourjs.fgldaterange.DateRangeHelper

PUBLIC TYPE tReportView RECORD
   period STRING,
   days   INTEGER
END RECORD

PUBLIC FUNCTION inputReport(rec tReportView INOUT) RETURNS BOOLEAN
   LET int_flag = FALSE
   INPUT BY NAME rec.period ATTRIBUTES(WITHOUT DEFAULTS, UNBUFFERED)
      ON CHANGE period
         CALL showDays(rec)
   END INPUT
   RETURN NOT int_flag
END FUNCTION

PRIVATE FUNCTION showDays(rec tReportView INOUT) RETURNS ()
   VAR period DateRangeHelper.tDateRange
   LET period = DateRangeHelper.parseDateRange(rec.period)
   LET rec.days = period.days()
   DISPLAY BY NAME rec.days
END FUNCTION
```

When `ON CHANGE` fires: a range picked in the popup is sent to the program at once. Text that the
user typed is sent when the field loses the focus, as for any EDIT.

A screen default is a range you serialize before the dialog starts. This one is the month to
date:

```4gl
IMPORT FGL com.fourjs.fgldaterange.DateRangeHelper

PUBLIC FUNCTION monthToDate() RETURNS STRING
   VAR period DateRangeHelper.tDateRange
   LET period.startDate = MDY(MONTH(TODAY), 1, YEAR(TODAY))
   LET period.endDate = TODAY
   RETURN period.serialize()
END FUNCTION
```

### DISPLAY

To show a range that no dialog edits, use an EDIT with `NOENTRY`, or a LABEL, with the same
style. Neither opens the popup. A LABEL with the style does not load the calendar library at all.
`Summary.per`:

```per
LAYOUT (TEXT = "Summary")
  VBOX
    GRID
    {
     Period (EDIT)   [cPeriod                    ]
     Period (LABEL)  [cPeriodLabel               ]
    }
    END
  END
END

ATTRIBUTES
  EDIT  cPeriod      = FORMONLY.period      TYPE VARCHAR, STYLE = "dateRange", NOENTRY, SCROLL;
  LABEL cPeriodLabel = FORMONLY.periodLabel, STYLE = "dateRange";
END
```

```4gl
IMPORT FGL com.fourjs.fgldaterange.DateRangeHelper

PRIVATE FUNCTION showLast30Days() RETURNS ()
   VAR period DateRangeHelper.tDateRange
   VAR periodText STRING
   LET period.startDate = TODAY - 29
   LET period.endDate = TODAY
   LET periodText = period.serialize()
   DISPLAY periodText TO period
   DISPLAY periodText TO periodLabel
END FUNCTION
```

`SCROLL` is not needed on a field that is only displayed, since the runtime does not cut its
value. It does no harm, and the form keeps working if a dialog later edits the field.

### DISPLAY ARRAY and INPUT ARRAY

In a table, the date range is a column that holds the JSON value, with the same style. A
`DISPLAY ARRAY` shows each cell as a read-only label. In an `INPUT ARRAY` the current row's cell
is an edit with the popup, and the other rows show the range and stay disabled. `Campaigns.per`:

```per
LAYOUT (TEXT = "Campaigns")
  VBOX
    TABLE
    {
      Campaign                  Period                     Days
     [cCampaignName            |cPeriod                   |cDays  ]
     [cCampaignName            |cPeriod                   |cDays  ]
     [cCampaignName            |cPeriod                   |cDays  ]
     [cCampaignName            |cPeriod                   |cDays  ]
     [cCampaignName            |cPeriod                   |cDays  ]
    }
    END
  END
END

ATTRIBUTES
  EDIT cCampaignName = FORMONLY.campaignName TYPE VARCHAR;
  EDIT cPeriod       = FORMONLY.period       TYPE VARCHAR, STYLE = "dateRange", SCROLL;
  EDIT cDays         = FORMONLY.days         TYPE INTEGER, NOENTRY;
END

INSTRUCTIONS
  SCREEN RECORD srCampaigns(campaignName, period, days);
END
```

```4gl
IMPORT FGL com.fourjs.fgldaterange.DateRangeHelper

PUBLIC TYPE tCampaignView RECORD
   campaignName VARCHAR(40),
   period       STRING,
   days         INTEGER
END RECORD

PRIVATE DEFINE campaignList DYNAMIC ARRAY OF tCampaignView

PRIVATE FUNCTION addCampaign(campaignName STRING, firstDay DATE, lastDay DATE) RETURNS ()
   VAR period DateRangeHelper.tDateRange
   VAR row INTEGER = campaignList.getLength() + 1
   LET period.startDate = firstDay
   LET period.endDate = lastDay
   LET campaignList[row].campaignName = campaignName
   LET campaignList[row].period = period.serialize()
   LET campaignList[row].days = period.days()
END FUNCTION

#+ The days column of a row follows its period.
PRIVATE FUNCTION showDays(row INTEGER) RETURNS ()
   VAR period DateRangeHelper.tDateRange
   LET period = DateRangeHelper.parseDateRange(campaignList[row].period)
   LET campaignList[row].days = period.days()
END FUNCTION

PUBLIC FUNCTION displayCampaigns() RETURNS ()
   CALL campaignList.clear()
   CALL addCampaign("Welcome series", TODAY - 45, TODAY - 16)
   CALL addCampaign("Summer sale", TODAY + 10, TODAY + 40)
   OPEN WINDOW wCampaigns WITH FORM "Campaigns"
      ATTRIBUTES(TEXT = "Campaigns")
   LET int_flag = FALSE
   DISPLAY ARRAY campaignList TO srCampaigns.* ATTRIBUTES(UNBUFFERED)
      ON ACTION close
         EXIT DISPLAY
   END DISPLAY
   CLOSE WINDOW wCampaigns
END FUNCTION

PUBLIC FUNCTION editCampaigns() RETURNS BOOLEAN
   OPEN WINDOW wCampaigns WITH FORM "Campaigns"
      ATTRIBUTES(TEXT = "Campaigns")
   LET int_flag = FALSE
   INPUT ARRAY campaignList FROM srCampaigns.* ATTRIBUTES(WITHOUT DEFAULTS, UNBUFFERED)
      ON CHANGE period
         CALL showDays(arr_curr())
   END INPUT
   CLOSE WINDOW wCampaigns
   RETURN NOT int_flag
END FUNCTION
```

In an `INPUT ARRAY` the first click on another row moves the focus, and a second click opens the
popup. The popup closes when the table scrolls. Cut, copy, paste and column autofit use the
readable text, never the JSON.

### CONSTRUCT

In a `CONSTRUCT` the field is different, because the runtime builds the SQL condition itself
from what the field holds, as criteria for the `DATE` it searches. So:

- The field is bound to a `DATE` (`TYPE DATE`, or the column), and it is **not** `SCROLL`. Make
  it wide enough for 21 characters: the widget sends `11/01/2026:11/30/2026`, the runtime's own
  syntax for a range, and the program never reads JSON.
- **Every `CONSTRUCT` field needs a style that sets `dateRangeFormat` to the `DBDATE` format of
  the program.** That is `Edit.dateRangeConstruct` of the styles above. The runtime reads the
  criteria in the `DBDATE` format, and the widget cannot know it. Without the attribute, the
  format follows the language of the browser, and a user whose language differs from `DBDATE`
  sends the wrong dates: with a French browser and `DBDATE=MDY4/`, `05/11/2026 - 20/11/2026`
  becomes `05/11/2026:20/11/2026`, which the runtime reads as month 5 day 11 to month 20. The
  widget writes a warning to the browser console, once per field, when the attribute is missing.

The format to set is the order and the separator of `DBDATE`, with a four-digit year:

| `DBDATE` | `dateRangeFormat` |
| -------- | ----------------- |
| `MDY4/` | `MM/DD/YYYY` |
| `DMY4/` | `DD/MM/YYYY` |
| `Y4MD-` | `YYYY-MM-DD` |

The examples in the repository are run with `MDY4/` only.

`Search.per`, and the dialog:

```per
LAYOUT (TEXT = "Search")
  VBOX
    GRID
    {
     Order date  [cSearchDate            ]
     Customer    [cSearchCustomer        ]
    }
    END
  END
END

ATTRIBUTES
  EDIT cSearchDate     = FORMONLY.searchDate     TYPE DATE, STYLE = "dateRangeConstruct";
  EDIT cSearchCustomer = FORMONLY.searchCustomer TYPE VARCHAR;
END
```

```4gl
#+ The CONSTRUCT dialog, in the window of the Search form. Returns FALSE when the user cancels,
#+ else TRUE and the SQL condition: " 1=1" when nothing was entered.
PUBLIC FUNCTION constructCriteria() RETURNS (BOOLEAN, STRING)
   VAR whereText STRING
   LET int_flag = FALSE
   CONSTRUCT whereText ON orders.orderdate, orders.customer
      FROM searchDate, searchCustomer
   IF int_flag THEN
      RETURN FALSE, NULL
   END IF
   RETURN TRUE, whereText
END FUNCTION
```

The condition for a range looks like `orders.orderdate between '2026-10-21' and '2026-11-19'`
(as generated for SQLite). Put it in a `SELECT` with `PREPARE`, in parentheses, as any condition
from a `CONSTRUCT`.

What the user can type in the field, besides a `start - end` range that the widget converts: the
runtime accepts a single date, `>=11/01/2026`, `d1:d2` (also with spaces around the colon), `*`
and `|` lists, and the widget sends them exactly as typed. The runtime refuses `d1 - d2`, ISO
dates and an open range (`d1:`) with "Error in field", which is why the widget converts a
complete `start - end` before it reaches the runtime. A `d1:d2` value that the program puts in the
field is shown as `d1 - d2`.

## Using a range

Check that two periods do not overlap, for example in your model, where validation lives:

```4gl
IMPORT FGL com.fourjs.fgldaterange.DateRangeHelper

#+ TRUE when the two field values are ranges that share a day.
PUBLIC FUNCTION periodsOverlap(firstPeriod STRING, secondPeriod STRING) RETURNS BOOLEAN
   VAR firstRange DateRangeHelper.tDateRange
   VAR secondRange DateRangeHelper.tDateRange
   LET firstRange = DateRangeHelper.parseDateRange(firstPeriod)
   LET secondRange = DateRangeHelper.parseDateRange(secondPeriod)
   RETURN firstRange.overlaps(secondRange)
END FUNCTION
```

Use the two dates as host variables in SQL. They are plain `DATE`s, so the range is inclusive of
both days:

```4gl
IMPORT FGL com.fourjs.fgldaterange.DateRangeHelper

PUBLIC FUNCTION countOrdersIn(period DateRangeHelper.tDateRange) RETURNS INTEGER
   VAR orderCount INTEGER
   SELECT COUNT(*) INTO orderCount FROM orders
      WHERE orders.orderdate BETWEEN period.startDate AND period.endDate
   RETURN orderCount
END FUNCTION
```

## Format, presets and texts

A style can set two attributes besides `customWidget`:

| Attribute | Effect |
| --------- | ------ |
| `dateRangeFormat` | The display format, in [moment.js](https://momentjs.com/docs/#/displaying/format/) tokens: `DD/MM/YYYY`, `YYYY-MM-DD`, ... Default: the short numeric date of the GBC language (`MM/DD/YYYY` in en-US, `DD/MM/YYYY` in fr-FR). |
| `dateRangePresets` | `no` hides the predefined ranges: Today, Yesterday, Last 7 days, Last 30 days, This month, Last month. |

For example, a field that shows ISO dates and offers no predefined ranges:

```xml
<Style name="Edit.dateRangeIso">
  <StyleAttribute name="customWidget" value="dateRange" />
  <StyleAttribute name="dateRangeFormat" value="YYYY-MM-DD" />
  <StyleAttribute name="dateRangePresets" value="no" />
</Style>
```

The display format changes what the user sees and types. It does not change the value: the program
always gets the ISO JSON, except in a `CONSTRUCT`.

**Texts.** The buttons and the names of the predefined ranges are built in for the seven
languages GBC ships: English, German, Spanish, French, Portuguese, and Simplified and Traditional
Chinese. Another language uses the English texts. Day and month names in the calendar come from the
browser, in the language of the GBC. A customization overrides a text, or adds a language, in its
own `locales/<language>.json`:

```json
{ "dateRangeWidget": { "apply": "OK", "lastMonth": "Previous month" } }
```

The keys are `apply`, `cancel`, `customRange`, `today`, `yesterday`, `last7Days`, `last30Days`,
`thisMonth` and `lastMonth`. An override applies to the language of its file only: an override in
`en-US.json` does not replace the German texts.

## What the user can do

| To | The user |
| -- | -------- |
| Open the popup | clicks the field, or presses Alt+Down. Focus alone does not open it, so it does not appear when a dialog starts. |
| Pick a range | clicks a start and an end day, or one of the predefined ranges |
| Apply the choice | presses Enter, clicks Apply, or presses Tab, which also moves on |
| Close without applying | presses Escape. It does not cancel the dialog. |
| Type a range | types `start - end` in the display format, with a dash or an en dash and spaces around it |
| Type one day | types one date: a range of one day. One-digit months and days are fine (`1/5/2026`). |

In an `INPUT` the widget also reads ISO dates (`2026-11-05`) that the user types. (In a
`CONSTRUCT` only a complete `start - end` range is converted, see [CONSTRUCT](#construct).) Text
that is not a range, such as `next week`, stays in the field and reaches the program as typed. Undo (Ctrl+Z), cut, copy and
paste use the readable text and never put the JSON in the field or on the clipboard.

The popup opens only while the field can be edited. It follows the theme of the GBC, including
dark and high-contrast colours.

## Troubleshooting

| Symptom | Cause and fix |
| ------- | ------------- |
| The field shows `{"startDate":"2026-11-01","e`, and typing stops at the field width | The field has no `SCROLL`. Add it to every field or column that a dialog edits. |
| The field is a plain edit, not the widget | The style is not loaded (is `ui.Interface.loadStyles` called, and the `.4st` on `FGLRESOURCEPATH`?), the field's `STYLE` does not name a style with `customWidget`, or the GBC in use does not have the widget. Check that the application selects your customization (`<GBC>` or `?gbc=`): a wrong name or folder layout falls back silently to the default GBC, so look at the files the page loads. |
| The whole GBC fails to load after adding the widget | The customization was built without `--vite`. |
| A console error mentions `modulum`, `context.oo` or `context.declare` | The widget supports GBC 6.00.04, 6.00.07, 6.00.09 and 6.00.10. On another version it may not be able to create its classes. |
| In a `CONSTRUCT`, the wrong dates are searched, for some users | The style has no `dateRangeFormat`, or one that is not the `DBDATE` format. The console shows a warning for the first. |
| A `CONSTRUCT` shows "Error in field" | The runtime refused what was typed: `d1 - d2` that the widget could not convert, a single ISO date, or an open range (`d1:`). |
| `deserialize` returns `FALSE` | The value is `NULL` (an empty field), the user typed text that is not a range, or a date is not ISO. |
| Error `-6611` | A method that returns a value was called with its result discarded. Use it in an `IF` or a `LET`. |
| A range you declared with `VAR` is 1899-12-31 to 1899-12-31, not empty | A `DATE` starts at 1899-12-31. Call `clear()`, or `deserialize()`. |
| The popup does not open | Focus alone does not open it: click the field, or press Alt+Down. In an `INPUT ARRAY` only the current row is editable, so click once to move to a row and again to open. A field with `NOENTRY` never opens it. If the browser console shows that jQuery or daterangepicker failed to download, a typed range still works, but the popup does not. |
| The popup has English texts | The GBC language is not one of the seven built in. Add the language in `locales/<language>.json`. |
| A new version of the package changes nothing in the browser | The customization has its own copy of the widget. Delete its old `js/daterange` and `vendor/daterange`, copy `gbc/` again and rebuild. |
| The console logs `templateService.registerRawTemplate: template id already exists : DateRangeWidget` | A `DateRangeWidget.tpl.html` of version 0.1.0 is still in the customization's `js/daterange`, next to the new `DateRangeWidget.template.html`. The widget works, but delete the old folders and copy the new ones, or a later change to the template is overridden by the stale file. |

## Limits

- The calendar has no keyboard navigation (a limit of daterangepicker): keyboard users type the
  range.
- `DATEEDIT` is not covered, in a `CONSTRUCT` either. Only an EDIT takes the style.
- The widget is not tested in a ButtonEdit.
- The predefined ranges are computed when a field first opens its popup, so a form left open past
  midnight keeps the previous day's "Today" until it is reopened.

[README.md](README.md) has the rest: the libraries and why they are vendored, how the widget
works in each GBC generation, and what has been checked and how.
