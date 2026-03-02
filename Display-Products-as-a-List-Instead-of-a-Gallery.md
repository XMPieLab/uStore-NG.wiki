## Display Products as a List Instead of a Gallery

### Overview

By default, uStore displays products in a gallery (grid) layout. The following CSS snippet overrides that behavior and renders products as a full-width list, with the product image and name on the left and the quantity controls and "Add to cart" button on the right.

### Before / After
Before:

<kbd><img alt="products-gallery-list-before-800" src="https://github.com/user-attachments/assets/6221c468-a655-4936-af6e-9ea55079583f" /></kbd>

After:

<kbd><img alt="products-gallery-list-after-800" src="https://github.com/user-attachments/assets/8b772b28-6f90-46da-b865-fedb15474ea8" /></kbd>

### The Problem that Needed Solving

The gallery layout is driven by `.gallery .main` having `flex-wrap: wrap`, which causes product items to flow into a grid. The fix is to force `flex-wrap: nowrap` and `flex-direction: column`, then style each product item as a horizontal row.

### CSS

Add the following to your store's custom CSS (edit store > Customize Theme > Custom CSS):
```css
/* Product gallery as list */
.main-content,
.gallery,
.gallery .main {
  box-sizing: border-box;
}

.gallery .main {
  display: flex;
  flex-direction: column;
  flex-wrap: nowrap;
}

.product-item {
  display: flex;
  flex-direction: row;
  align-items: center;
  width: 100% !important;
  max-width: 100% !important;
  padding: 10px 0 !important;
  border-bottom: 1px solid #e0e0e0;
  box-sizing: border-box;
}

.product-item .image-wrapper {
  flex-shrink: 0;
  width: 60px !important;
  height: 60px !important;
  margin-right: 16px;
}

.product-item .image-wrapper img {
  width: 60px !important;
  height: 60px !important;
  object-fit: contain;
}

.product-item .product-name {
  flex: 1;
  max-height: none !important;
}

.product-item .product-description {
  flex: 2;
  max-height: 3em !important;
  overflow: hidden;
  color: #666;
  font-size: 0.85em;
  margin: 0 24px;
}

.product-item .add-to-cart {
  flex-shrink: 0;
  margin-left: auto;
}

.product-item .add-to-cart-controls {
  display: flex;
  flex-direction: row;
  align-items: center;
  gap: 16px;
}
```


### Notes

- This CSS applies globally to all product galleries in the store. If you want to limit it to specific pages or categories, you will need to scope the selectors further.
- The image size is fixed at 60x60px. Adjust the `width` and `height` values in `.image-wrapper` and `.image-wrapper img` if you prefer larger thumbnails.
- Tested on the AquaBlue theme.
