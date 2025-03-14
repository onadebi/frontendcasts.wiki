># CSS Grid
It is a powerful layout system in CSS that allows developers to design web pages using a grid-based structure. It enables precise placement of elements in rows and columns, making it an excellent choice for complex layouts.

### <u>Basics of CSS Grid</u>
CSS Grid operates on two fundamental components:
- Grid Container → The element with display: grid;
- Grid Items → The child elements of the grid container.
###Example of a Simple Grid
```css
.container {
  display: grid;
  grid-template-columns: 100px 200px auto;
  grid-template-rows: 50px 100px;
  gap: 10px; /* Space between grid items */
}
.item {
  background-color: lightblue;
  padding: 20px;
  text-align: center;
}
```

```html
<div class="container">
  <div class="item">1</div>
  <div class="item">2</div>
  <div class="item">3</div>
  <div class="item">4</div>
  <div class="item">5</div>
  <div class="item">6</div>
</div>
```
###Explanation:
- grid-template-columns: 100px 200px auto; → Creates 3 columns with fixed and flexible widths.
- grid-template-rows: 50px 100px; → Creates 2 rows.
- gap: 10px; → Adds space between grid items.

## <u>Defining Columns & Rows</u>
Using `repeat()`
Instead of manually defining sizes, you can use `repeat()`.
```css
grid-template-columns: repeat(3, 1fr); /* Creates 3 equal columns */
grid-template-rows: repeat(2, 100px); /* Creates 2 rows of 100px */
```
- `1fr` (Fraction) → Distributes remaining space proportionally.
#### Using auto-fit and auto-fill
```css
grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));
```
- `auto-fit` → Expands items to fill the space.
- `auto-fill` → Creates additional empty tracks if space allows.


### Placing Items in the Grid
Using `grid-column` and `grid-row`
You can place grid items in specific positions.
```css
.item1 {
  grid-column: 1 / 3; /* Spans from column 1 to 3 */
  grid-row: 1 / 2; /* Spans from row 1 to 2 */
}
```
#### Using `grid-area` (Shortcut)
Instead of `grid-column` and `grid-row`, you can use `grid-area`
```css
.item1 {
  grid-area: 1 / 1 / 2 / 3; /* row-start / column-start / row-end / column-end */
}
```

### <u>Named Grid Areas</u>
Instead of using numeric positions, you can name grid areas for better readability.
```css
.container {
  display: grid;
  grid-template-areas:
    "header header"
    "sidebar main";
  grid-template-columns: 200px auto;
  grid-template-rows: 50px auto;
}
.header { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main { grid-area: main; }
```

### <u>Justification & Alignment</u>
CSS Grid provides properties to align items:

- `justify-items: start | center | end | stretch;` → Aligns items horizontally.
- `align-items: start | center | end | stretch;` → Aligns items vertically.
- `place-items: center;` → Short for `align-items` + `justify-items`.

For aligning the grid itself:
- `justify-content: start | center | space-between | space-around;`
- `align-content: start | center | space-between | space-around;`
- `place-content: center;` → Short for `align-content` + `justify-content`.

### <u>Responsive Grid Layout</u>
Grid makes responsive design easier with `minmax()`, `auto-fit`, and `auto-fill`.
```css
.container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 10px;
}
```
- Adjusts column sizes dynamically while maintaining responsiveness.


># Notes
##Grid vs. Flexbox

# 🏗️ CSS Grid vs. 📏 Flexbox

## 1️⃣ Key Differences

| **Feature**         | **CSS Grid** 🏗️                 | **Flexbox** 📏                 |
|---------------------|--------------------------------|------------------------------|
| **Layout Type**     | 2D (Rows & Columns)           | 1D (Row OR Column)           |
| **Best For**        | Complex layouts, overall page structure | Aligning items within a container |
| **Alignment**       | Precise control over both axes (horizontal & vertical) | Works well along a single axis |
| **Responsiveness**  | More predictable with `auto-fit` and `minmax()` | Great for wrapping elements dynamically |
| **Item Placement**  | Items can be placed anywhere in the grid | Items flow naturally and shift positions flexibly |

---

## 2️⃣ When to Use Grid vs. Flexbox?

| **Scenario**                                  | **Best Choice**  |
|----------------------------------------------|----------------|
| Page layout with headers, sidebars, and footers | **Grid** 🏗️   |
| Navbar or inline navigation menu              | **Flexbox** 📏  |
| Form layout with labels and inputs            | **Flexbox** 📏  |
| Complex web app UI with rows & columns        | **Grid** 🏗️   |
| Aligning items inside a card or button group  | **Flexbox** 📏  |

---

## 3️⃣ Is Grid More Powerful?

✅ **For Full Layouts → Yes, Grid is more powerful!**  
It gives better control over large-scale designs and precise item placement.

✅ **For Simple Alignments → No, Flexbox is more efficient!**  
Flexbox is easier when working with a single row/column, such as buttons, menus, or forms.






