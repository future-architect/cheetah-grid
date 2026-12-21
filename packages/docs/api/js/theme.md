---
order: 250
---

# Theme

Can set theme to Cheetah Grid.  
Can settings for grid instance or global.

## Grid instance

Set a theme to the `theme` property of the grid instance.  
Built-in themes are `MATERIAL_DESIGN` and `BASIC`.

<code-preview>

::: code-group

```js [main.js]
import { createGrid } from "./grid-builder.js";
const grid = createGrid(document.querySelector(".sample1"));

const themeSelect = document.querySelector(".theme-select1");
themeSelect.onchange = function () {
  grid.theme = cheetahGrid.themes.choices[themeSelect.value];

  /* The `theme` property of the grid instance can also be set as a string. */
  // grid.theme = themeSelect.value;
};
themeSelect.onchange();
```

```html [HTML]
<label>theme</label>
<select class="theme-select1">
  <option value="" selected="true">unset</option>
  <option value="MATERIAL_DESIGN">MATERIAL_DESIGN</option>
  <option value="BASIC">BASIC</option>
</select>
<div class="sample1 demo-grid small"></div>
```

<<< ./snippets/theme/grid-builder.js

:::

</code-preview>

## Global theme

Set a theme to the `cheetahGrid.themes.default` property.
(default MATERIAL_DESIGN.)

<code-preview>

::: code-group

```js [main.js]
import { createGrid, girdInstances } from "./grid-builder.js";
createGrid(document.querySelector(".sample2"));

const themeSelect = document.querySelector(".theme-select2");
themeSelect.onchange = function () {
  cheetahGrid.themes.default = cheetahGrid.themes.choices[themeSelect.value];

  // redraw all the grids
  girdInstances.forEach((grid) => grid.invalidate());
};

themeSelect.onchange();
```

```html [HTML]
<label>theme</label>
<select class="theme-select2">
  <option value="MATERIAL_DESIGN" selected="true">MATERIAL_DESIGN</option>
  <option value="BASIC">BASIC</option>
</select>
<div class="sample2 demo-grid small"></div>
```

<<< ./snippets/theme/grid-builder.js

:::

</code-preview>

## Extend theme

To extend the theme, do as follows.

<code-preview>

::: code-group

```js [main.js]
import { createGrid } from "./grid-builder.js";
const grid = createGrid(document.querySelector(".sample3"));

const userTheme = {
  color: "red",
  frozenRowsColor: "red",
  defaultBgColor: "#FDD",
  frozenRowsBgColor: "#EAA",
  selectionBgColor: "#FDA",
  highlightBgColor: "#FDC",
  underlayBackgroundColor: "#FEE",
  // You can also change the theme apply in the state by using callback.
  frozenRowsBorderColor(args) {
    const {
      row,
      grid: { frozenRowCount },
    } = args;
    if (frozenRowCount - 1 === row) {
      return ["#F88" /*top*/, "#F88" /*right and left*/, "red" /*bottom*/];
    } else {
      return "#F88";
    }
  },
  borderColor(args) {
    const {
      col,
      grid: { colCount },
    } = args;
    if (colCount - 1 === col) {
      return ["red" /*top*/, "#F88" /*right*/, "red" /*bottom*/, null /*left*/];
    } else {
      return ["red" /*top and bottom*/, null /*right and left*/];
    }
  },
  highlightBorderColor: "#FD5",
  checkbox: {
    uncheckBgColor: "#FDD",
    checkBgColor: "rgb(255, 73, 72)",
    borderColor: "red",
  },
  button: {
    color: "#FDD",
    bgColor: "#F55",
  },
  font: "16px sans-serif",
  header: {
    sortArrowColor: "#D00",
  },
  messages: {
    infoBgColor: "gray",
    errorBgColor: "red",
    warnBgColor: "yellow",
    boxWidth: 12,
    markHeight: 15,
  },
  indicators: {
    topLeftColor: "blue",
    topLeftSize: 10,
    topRightColor: "blue",
    topRightSize: 10,
    bottomLeftColor: "blue",
    bottomLeftSize: 10,
    bottomRightColor: "blue",
    bottomRightSize: 10,
  },
};
grid.theme = userTheme;
```

```html [HTML]
<div class="sample3 demo-grid small"></div>
```

<<< ./snippets/theme/grid-builder.js

:::

</code-preview>

## Visually group adjacent cells with the same value

Click **Team** to bring matching records together, then click **Task** to
change the groups. Scroll to see how each label stays centered on its full
group, even when part of the group is outside the viewport.

This example changes only the drawing. Selection and copying still work on
individual cells. It assumes synchronous records and one row per record.
The example clears cached groups after sorting. If you edit team names or
insert or remove records, clear the cache and redraw the grid as well.

<code-preview>

```html
<div class="team-grid demo-grid small"></div>
```

```js
// Cache each run once in display order, including offscreen rows.
const groups = new Map();
function groupAt(grid, row) {
  if (!groups.has(row)) {
    const { team } = grid.getRowRecord(row);
    let first = row;
    let last = row;
    while (
      first > grid.frozenRowCount &&
      grid.getRowRecord(first - 1).team === team
    ) {
      first--;
    }
    while (
      last + 1 < grid.rowCount &&
      grid.getRowRecord(last + 1).team === team
    ) {
      last++;
    }
    const group = { first, last };
    for (let i = first; i <= last; i++) groups.set(i, group);
  }
  return groups.get(row);
}

class TeamColumn extends cheetahGrid.columns.type.Column {
  drawInternal(team, context, style, helper, grid) {
    const { col, row } = context;
    const { first, last } = groupAt(grid, row);
    const top = grid.getCellRelativeRect(col, first).top;
    const bottom = grid.getCellRelativeRect(col, last).bottom;
    const rect = context.getRect();
    // Each cell paints only its slice of the same label. For an even
    // number of rows the label can straddle the middle boundary.
    helper.drawWithClip(context, (ctx) => {
      ctx.textAlign = "center";
      ctx.textBaseline = "middle";
      const color = style.color || helper.theme.color;
      ctx.fillStyle = helper.getColor(color, col, row, ctx);
      if (style.font) ctx.font = style.font;
      ctx.fillText(team, rect.left + rect.width / 2, (top + bottom) / 2);
    });
  }
}

const grid = new cheetahGrid.ListGrid({
  parentElement: document.querySelector(".team-grid"),
  header: [
    {
      field: "team",
      caption: "Team",
      width: 120,
      columnType: new TeamColumn(),
      sort: true,
    },
    { field: "task", caption: "Task", width: 160, sort: true },
  ],
});
grid.theme = {
  borderColor({ grid, col, row }) {
    const line = "#b0bec5";
    if (col !== 0 || row < grid.frozenRowCount) return line;
    const { first, last } = groupAt(grid, row);
    // Hide both sides of each shared edge: top, right, bottom, left.
    return [
      row === first ? line : null,
      line,
      row === last ? line : null,
      line,
    ];
  },
};
const { DataSource } = cheetahGrid.data;
const source = DataSource.ofArray([
  { team: "Blue", task: "Design" },
  { team: "Blue", task: "Review" },
  { team: "Green", task: "Build" },
  { team: "Green", task: "Test" },
  { team: "Green", task: "Deploy" },
  { team: "Red", task: "Monitor" },
  { team: "Blue", task: "Plan" },
  { team: "Blue", task: "Document" },
]);
source.listen(DataSource.EVENT_TYPE.UPDATED_ORDER, () => groups.clear());
grid.dataSource = source;
```

</code-preview>

<script setup>
import {onBeforeUnmount} from 'vue'
onBeforeUnmount(() => {
  window.cheetahGrid.themes.default = 'MATERIAL_DESIGN'
})
</script>
