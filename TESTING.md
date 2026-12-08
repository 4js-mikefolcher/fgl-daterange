# Testing the widget in a browser

The BDL side is covered by fglunit (`make test`), and the runtime side of the examples by
4js-fgltest through GGC (`make uitest`: what the program sends to the front end and what it
accepts). The widget runs in a browser, and neither the build, the Node checks nor GGC can show
how it behaves there. This is the checklist for the first run on a real GBC. `examples/` has a
screen for each section.

Run it on **each** GBC you support: 6.00.10, 6.00.09 or 6.00.07 (jsface and `modulum`), and a GBC
where those are removed (the 6.00.04 tree). `make gas` in `examples/` builds the customization with
`gbc build --vite` and serves the examples with a standalone `httpdispatch` (see "Examples" in
the README): once per GBC project, each with its own `GASPORT`. Or deploy the customization
yourself and start the examples on your own GAS. Keep the browser console open.

## A. Both generations, once

- [ ] The widget loads: no `modulum is not defined`, no `context.oo is undefined`, and no
  "this GBC has neither context.declare ... nor context.oo.Class" error in the console.
- [ ] A field with the `dateRange` style is the date range widget, and one without it is a plain
  edit.

## B. Input (menu: Input)

- [ ] The JSON value shows as `11/01/2026 - 11/30/2026` (the second field as `2026-11-01 - ...`,
  without predefined ranges).
- [ ] Typing a range, one date, `1/5/2026 - 1/20/2026` and `next week` behave as in the README.
- [ ] Optional, a field without `dateRangeFormat` and the browser language `bg-BG` or `ar-SA`: the
  default format is `DD.MM.YYYY` or `DD/MM/YYYY`, and typing `05.11.2026 - 20.11.2026` (or with
  `/` for `ar-SA`) is read as a range. In `bg-BG`, `05.11.2026 г. - 20.11.2026 г.` is read too,
  and in `ko-KR` the native `2026. 11. 05. - 2026. 11. 20.` (the field itself shows the date
  without the trailing literal).
- [ ] The popup opens on click and on Alt+Down. Enter applies, Escape closes without cancelling
  the dialog, Tab applies and moves on.
- [ ] Ctrl+Z, Ctrl+X, Ctrl+V and a right-click Copy never put JSON in the field or on the
  clipboard.
- [ ] `ON CHANGE` fires: the "As BDL reads them" part updates.
- [ ] The LABEL at the bottom shows the range.

## C. Construct (menu: Construct)

- [ ] The search field is the date range widget, with the calendar icon. In the DOM its class is
  `gbc_DateRangeConstructWidget`.
- [ ] The field uses the `dateRangeConstruct` style, and its `dateRangeFormat` equals the program's
  `DBDATE` (the default `MDY4/` is `MM/DD/YYYY`). The console shows no
  "no dateRangeFormat" warning. (Take `dateRangeFormat` out of the style once: the warning
  appears, once for the field.)
- [ ] With the browser language set to one that writes the day first (fr-FR, de-DE), the field
  still shows and sends `MM/DD/YYYY`: the same range gives the same `BETWEEN` as in en-US. (The
  format is pinned by the style, not taken from the language.)
- [ ] Pick a range: the field shows `start - end`. Accept: the "Generated condition" field shows a
  `BETWEEN` on `orders.orderdate`, and the table shows the orders in the range.
- [ ] Type `11/01/2026 - 11/30/2026` and tab away: the same result.
- [ ] `>=11/01/2026`, a single date, `d1:d2`, `d1|d2` and `<>` reach the runtime as typed. The
  runtime refuses `d1 - d2`, ISO dates and `d1:`, with "Error in field": the widget must never
  send those.
- [ ] No console error after the cursor is placed beyond the end of the text.
- [ ] "New search" clears the field, and the widget works again.

## D. Display (menu: Display)

- [ ] The EDIT fields with `NOENTRY` and the LABEL show the formatted range and never open a
  popup.
- [ ] "Previous month" and "Next month" change the month browser, in both the EDIT and the LABEL.

## E. Display array (menu: Display array)

- [ ] The Period column shows the range, never JSON.
- [ ] Autofit (double-click a column border) sizes the column to the readable text.
- [ ] Select cells, copy and paste: the readable text.
- [ ] A current or selected row keeps legible text in the default, dark and high-contrast themes.
- [ ] A narrow column shows an ellipsis.
- [ ] The Details action reports the right dates for the current row.

## F. Input array (menu: Input array)

- [ ] The current row's period is editable, the other rows show the range and are disabled.
- [ ] A click on another row moves the focus, a second click opens the popup.
- [ ] The popup is under the cell, and flips up near the bottom of the table.
- [ ] Picking a range commits to the right row, and the Days column follows.
- [ ] Alt+Down, Escape and Tab behave as in B. Arrow Down with the popup open closes it without
  applying.
- [ ] Scrolling the table closes the popup. The first click does not close it through a scroll
  event.
- [ ] A click on another row applies the choice made so far.
- [ ] Appending rows does not leave a stale popup.
- [ ] Accept saves ("Campaigns saved."). Two overlapping campaigns are refused and the dialog
  stays open.
- [ ] Display array, then Input array, then Display array switches the cells (LABEL, EDIT,
  LABEL) and shows the saved change.

## Results

The boxes above are the template: they stay empty. Each run is recorded here, newest first, by
section. An item that is not listed was not run.

### GBC 6.00.10, 7 December 2026

By hand, in the built-in browser of the Claude desktop app (Chromium 156, en-US, dark theme), on
`make gas GBCPROJECT=<6.00.10 project> GASPORT=6420`. The customization was built with
`gbc build --vite`. The console showed no error in any screen.

- **A.** The widget loads, with none of the three errors. The date range fields are the widget; the
  Customer field of the Construct screen, which has no style, is a plain edit.
- **B.** The first field shows the current range as `12/01/2026 - 12/07/2026`. The second field has
  no predefined ranges and shows ISO dates (`2026-12-02 - 2026-12-15`). Typing
  `1/5/2026 - 1/20/2026` is read as a range (`01/05/2026 - 01/20/2026`, 16 days). The popup opens on
  click with its predefined ranges, and picking one fills the field. Escape closes the popup
  without cancelling the dialog. Tab applies the value and moves on. `ON CHANGE` fires: the "As BDL
  reads them" part updates, JSON included. The LABEL shows the range. Text that is not a range
  reaches the program as typed, and the program refuses it with its own message.
- **C.** The search field is the widget with the calendar icon, one element of class
  `gbc_DateRangeConstructWidget`, and the console shows no "no dateRangeFormat" warning. Typing
  `10/21/2026 - 11/19/2026` and accepting gives
  `orders.orderdate between '2026-10-21' and '2026-11-19'` and 15 orders. The count depends on the
  day: the sample orders go back from today, two days apart. "New search" clears the field and the
  popup works again.
- **D.** The EDIT with `NOENTRY` and the LABEL show the range, and a click on the EDIT opens no
  popup. "Previous month" changes both.
- **E.** The Period column shows the range, never JSON. Details reports the right dates for the
  current row (`Welcome series runs from 10/23/2026 to 11/21/2026 (30 days).`).
- **F.** Two clicks on a period cell of another row open the popup under the cell. Picking "Last 7
  days" commits `12/01/2026 - 12/07/2026` to that row, and the Days column follows (7). Accepting
  with two overlapping campaigns is refused (`Welcome series and Autumn sale overlap.`), and the
  dialog stays open.

Not run:

- **B.** Enter and Alt+Down; one date and `next week`; the clipboard shortcuts and right-click Copy;
  the `bg-BG`, `ar-SA` and `ko-KR` languages.
- **C.** Picking a range in the popup of the search field; the `fr-FR` and `de-DE` languages; tabbing
  away from a typed range; the other criteria (`>=`, a single date, `d1:d2`, `d1|d2`, `<>`);
  taking `dateRangeFormat` out of the style; the cursor beyond the end of the text.
- **D.** "Next month".
- **E.** Autofit, copy and paste of cells, the default and high-contrast themes, a narrow column.
- **F.** That the other rows are disabled; the popup flipping up near the bottom of the table;
  scrolling the table with the popup open; a click on another row with the popup open; appending
  rows; accepting a valid array ("Campaigns saved."); Display array, then Input array, then
  Display array.
