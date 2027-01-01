# Bootstrap Grid Tricks: Order, Offset, Nesting and Alignment 🧩

![Bootstrap Grid Tricks: Order, Offset, Nesting and Alignment](cover.png)

> Advanced Bootstrap 5 grid: change the order of blocks on a phone, move and centre columns, nest rows and make columns of equal height.

📖 Read on the blog: [blog.zimin.dev/bootstrap-grid-offset-order-nesting-alignment](https://blog.zimin.dev/bootstrap-grid-offset-order-nesting-alignment/)

▶️ Live demo: [zimindev.github.io/blog-bootstrap-grid-advanced](https://zimindev.github.io/blog-bootstrap-grid-advanced/)

Hi, friends! You know rows and columns already. Now the questions that come on the second day: how to put a picture above the text on a phone, how to centre one narrow column, how to push a button to the bottom of a card. In the demo the picture and the text change places on a phone.

```html
<div class="container py-3">
  <div class="row g-4 align-items-center">
    <div class="col-md-6 order-md-2">
      <div class="bg-success text-white rounded p-5 text-center fs-1">🌴</div>
    </div>
    <div class="col-md-6 order-md-1">
      <h2>A palm for your office</h2>
      <p class="mb-0">First in HTML is the picture, so a phone shows it at the top.</p>
    </div>
  </div>

  <div class="row mt-4">
    <div class="col-8 col-md-4 mx-auto">
      <div class="bg-warning-subtle border rounded p-3 text-center">One column in the centre</div>
    </div>
  </div>
</div>
```

## Order

- `order-1` … `order-5`: the place in the line, `order-first` and `order-last`: to the edges.
- With letters, `order-md-2`, it works only from that width.

```html
<div class="row">
  <aside class="col-md-3 order-last order-md-first">Filters</aside>
  <main class="col-md-9">Goods</main>
</div>
```

Be careful: only the picture changes. The Tab key and a screen reader still go in the order of HTML. So do not shuffle buttons and form fields this way.

## Offset and centre

```html
<!-- an empty place of 3 parts, then a column of 6: it is in the centre -->
<div class="col-md-6 offset-md-3">…</div>

<!-- the same for any width -->
<div class="row justify-content-center">
  <div class="col-md-7">…</div>
</div>

<!-- the second column goes to the right edge -->
<div class="row">
  <div class="col-md-4">Logo</div>
  <div class="col-md-4 ms-auto">Phone</div>
</div>
```

## Alignment from top to bottom

- `align-items-center` on a row: all columns in the middle.
- `align-self-end` on a column: only this one goes down.
- Without these classes columns are stretched, and that is useful for equal cards.

```html
<div class="row g-4">
  <div class="col-md-4">
    <!-- h-100: all cards are as high as the highest one -->
    <div class="card h-100">
      <div class="card-body d-flex flex-column">
        <h3 class="h5">Fern</h3>
        <p>Short text.</p>
        <!-- mt-auto pushes the button to the bottom -->
        <a href="#" class="btn btn-success mt-auto">Buy</a>
      </div>
    </div>
  </div>
</div>
```

## A row inside a column

An inner row has its own 12 parts. They are counted from the width of the parent column, not of the page:

```html
<div class="row">
  <div class="col-lg-8">
    <div class="row g-2">
      <div class="col-6">a half of these 8 parts</div>
      <div class="col-6">another half</div>
    </div>
  </div>
  <div class="col-lg-4">Sidebar</div>
</div>
```

Do not put a `container` inside a column: a `row` is enough.

## Break the line

```html
<div class="row">
  <div class="col-4">1</div>
  <div class="col-4">2</div>
  <div class="w-100"></div>   <!-- the next column starts a new line -->
  <div class="col-4">3</div>
</div>
```

## Blocks of different height

A usual grid keeps straight lines, so under a low card there is an empty place. If you want a wall of photos like Pinterest, try CSS columns:

```css
.photo-wall { columns: 3 260px; column-gap: 1rem; }
.photo-wall > * { break-inside: avoid; margin-bottom: 1rem; }
```

The cards go from top to bottom here, so it is good for photos and bad for a list of news.

## Code examples

The demo is in `index.html`, `style.css` and `script.js`. Bootstrap 5.3.9 is loaded from jsDelivr. All snippets from the article as separate files:

- [01-intro.html](examples/01-intro.html)
- [02-order.html](examples/02-order.html)
- [03-offset-and-centre.html](examples/03-offset-and-centre.html)
- [04-alignment-from-top-to-bottom.html](examples/04-alignment-from-top-to-bottom.html)
- [05-a-row-inside-a-column.html](examples/05-a-row-inside-a-column.html)
- [06-break-the-line.html](examples/06-break-the-line.html)
- [07-blocks-of-different-height.css](examples/07-blocks-of-different-height.css)

---

Author: [Sasha Zimin](https://zimin.dev) · Blog: [blog.zimin.dev](https://blog.zimin.dev)
