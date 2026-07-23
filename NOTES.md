# Project Notes

## Project Goal

Create a responsive card layout using **CSS Grid** based on a Figma design.

---

# Concepts Applied

## 1. height vs min-height

```css
.container{
    min-height: 100vh;
}
```

**Purpose**

- `height` sets a fixed height.
- `min-height` allows the element to grow when content increases.

---

## 2. Viewport Units (vh & vw)

```css
.container{
    min-height: 100vh;
}
```

**Purpose**

- `1vh` = 1% of the viewport height.
- `1vw` = 1% of the viewport width.

Used to create responsive layouts.

---

## 3. Viewport

The viewport is the visible area of a webpage inside the browser window.

Example:

- `100vh` = Full browser height
- `100vw` = Full browser width

---

## 4. CSS Grid

```css
.box_container{
    display: grid;
}
```

**Purpose**

Creates a two-dimensional layout with rows and columns.

---

## 5. grid-template-columns

```css
grid-template-columns: repeat(2, 1fr);
```

**Purpose**

Defines the number and width of the grid columns.

---

## 6. repeat()

```css
grid-template-columns: repeat(4, 1fr);
```

**Purpose**

Repeats the same column definition without writing it multiple times.

---

## 7. fr Unit

```css
grid-template-columns: 1fr 1fr;
```

**Purpose**

Distributes the available space equally between columns.

---

## 8. gap

```css
gap: 24px;
```

**Purpose**

Adds consistent spacing between grid items.

---

## 9. Figma

Used to inspect:

- Width
- Height
- Colors
- Spacing
- Border Radius

before writing CSS.

---

# Challenges

- Understanding how CSS Grid creates rows and columns.
- Choosing between `height` and `min-height`.
- Learning how the `fr` unit distributes space.
- Building a responsive layout.

---

# Key Takeaways

- `min-height` is more flexible than `height`.
- `vh` and `vw` make layouts responsive.
- CSS Grid simplifies two-dimensional layouts.
- `repeat()` keeps grid code clean.
- `fr` distributes available space proportionally.
- `gap` creates consistent spacing without margins.
- Figma makes it easier to translate designs into code.