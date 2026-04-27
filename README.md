# LittleCSS

Ultra-lean CSS library

---

LittleCSS is an ultra-lean CSS library with a tiny size footprint yet includes most of the necessary CSS classes and helpers for 99% of projects.

The code is easily extendable and uses no pre-processors, taking advantage of latest modern CSS features.

Documentation and Examples: https://luckyshot.github.io/LittleCSS/

---

## Tables on Mobile

When using tables on mobile devices, you may encounter these common issues:

1. **Tables with many columns** - The table becomes too wide and causes the entire page to scroll horizontally
2. **Long text in cells** - URLs, long filenames, or continuous English text may break out of cell boundaries
3. **Inconsistent column widths** - Columns may have unpredictable widths on different screen sizes

LittleCSS provides several utility classes to solve these problems.

---

### Quick Reference

| Class | Purpose | Use Case |
|-------|---------|----------|
| `.table-scroll` | Allow horizontal scrolling for wide tables | Multi-column tables |
| `.table-text-wrap` | Make long text wrap inside cells | Tables with long URLs/filenames |
| `.table-layout-fixed` | Fixed table layout for precise control | Need consistent column widths |
| `.text-break` | Force break text at any character | Extra long continuous text |
| `.text-truncate` | Truncate text with ellipsis | Limited space, show tooltip |

---

### 1. Basic Table (Few Columns)

For tables with 3-5 columns, the default behavior usually works well on mobile.

**Recommended Structure:**
```html
<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Email</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>John Doe</td>
            <td>john@example.com</td>
            <td>Active</td>
        </tr>
    </tbody>
</table>
```

**Expected Behavior:**
- **Desktop**: Columns auto-adjust based on content
- **Mobile (375px)**: Columns may wrap or stack if using responsive grid
- **No page scroll**: Table stays within viewport

**Verification:**
- ✅ Table width ≤ viewport width
- ✅ No horizontal scrollbar on body
- ✅ Text readable without zooming

---

### 2. Table with Many Columns (≥ 6 columns)

When a table has 6 or more columns, it will likely exceed the mobile viewport width. Use `.table-scroll` to allow the table to scroll horizontally while keeping the rest of the page fixed.

**Recommended Structure:**
```html
<div class="table-scroll">
    <table>
        <thead>
            <tr>
                <th>ID</th>
                <th>Name</th>
                <th>Email</th>
                <th>Phone</th>
                <th>City</th>
                <th>Country</th>
                <th>Status</th>
            </tr>
        </thead>
        <tbody>
            <!-- rows -->
        </tbody>
    </table>
</div>
```

**How it works:**
- `.table-scroll` adds `overflow-x: auto` to the container
- Only the table itself scrolls horizontally
- The rest of the page stays in place
- Includes `-webkit-overflow-scrolling: touch` for smooth iOS scrolling

**Expected Behavior:**
- **Desktop**: Table displays normally
- **Mobile (375px)**: Table scrolls horizontally within its container
- **No page scroll**: Only the table container scrolls, not the entire page

**Verification:**
- ✅ Table can scroll horizontally inside container
- ✅ Body/html has no horizontal scroll
- ✅ Touch scrolling feels smooth on iOS/Android

---

### 3. Table with Long Text (URLs, filenames, etc.)

When cells contain long continuous text (like URLs, file paths, or product codes without spaces), the text will not automatically wrap. Use `.table-text-wrap` or `.text-break` to handle these cases.

**Recommended Structure:**

**Option A: Wrap all cells in the table (Recommended)**
```html
<div class="table-scroll table-text-wrap">
    <table>
        <thead>
            <tr>
                <th>ID</th>
                <th>Profile URL</th>
                <th>API Endpoint</th>
                <th>Filename</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>1</td>
                <td>https://example.com/users/12345/profile/details</td>
                <td>https://api.example.com/v2/orders?expand=items</td>
                <td>very_long_filename_without_spaces.pdf</td>
            </tr>
        </tbody>
    </table>
</div>
```

**Option B: Wrap specific cells only**
```html
<div class="table-scroll">
    <table>
        <thead>
            <tr>
                <th>ID</th>
                <th>URL</th>
                <th>Status</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>1</td>
                <td class="text-break">https://very-long-url.com/path</td>
                <td>Active</td>
            </tr>
        </tbody>
    </table>
</div>
```

**Option C: Truncate with ellipsis (show tooltip)**
```html
<div class="table-scroll table-layout-fixed">
    <table>
        <col style="width: 20%">
        <col style="width: 60%">
        <col style="width: 20%">
        <thead>
            <tr>
                <th>ID</th>
                <th>URL</th>
                <th>Status</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>1</td>
                <td style="max-width: 0;" class="text-truncate" title="https://very-long-url.com/path/to/resource">
                    https://very-long-url.com/path/to/resource
                </td>
                <td>Active</td>
            </tr>
        </tbody>
    </table>
</div>
```

**CSS Properties Used:**
- `overflow-wrap: break-word` - Break at word boundaries when possible
- `word-break: break-word` - Break within words if necessary
- `hyphens: auto` - Add hyphens when breaking words (browser support varies)
- `word-break: break-all` - Break at any character (use with `.text-break`)
- `text-overflow: ellipsis` - Show "..." for truncated text

**Expected Behavior:**
- **Long URLs**: Wrap at appropriate points (slashes, dots, etc.)
- **Continuous text**: Break within words to fit cell
- **No overflow**: Text stays within cell boundaries

**Verification:**
- ✅ Long URLs wrap inside cells
- ✅ No horizontal scroll caused by text overflow
- ✅ Text remains readable (not too squished)

---

### 4. Advanced: Fixed Table Layout

For precise control over column widths, use `.table-layout-fixed`. This is especially useful when:
- You need consistent column widths across rows
- You want to combine with `.text-truncate`
- Tables have dynamic content but need predictable layout

**Example:**
```html
<div class="table-scroll table-text-wrap">
    <table class="table-layout-fixed">
        <col style="width: 15%">
        <col style="width: 45%">
        <col style="width: 25%">
        <col style="width: 15%">
        <thead>
            <tr>
                <th>ID</th>
                <th>Description</th>
                <th>URL</th>
                <th>Actions</th>
            </tr>
        </thead>
        <tbody>
            <!-- rows -->
        </tbody>
    </table>
</div>
```

**How it works:**
- `table-layout: fixed` makes the table use the first row to determine column widths
- Column widths are distributed based on `<col>` elements or first row cells
- Performance is better because browser doesn't recalculate widths for each row

---

## Complete Example: Production-Ready Table

Here's a complete example that handles all edge cases:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mobile Table Example</title>
    <link rel="stylesheet" href="little.css">
</head>
<body>
    <div class="container-lg align-center pt-6">
        
        <h1 class="text-l4 mb-6">User Management</h1>

        <!-- 
          Recommended combination for most cases:
          - .table-scroll: Allow horizontal scroll if needed
          - .table-text-wrap: Wrap long text in cells
          - .table-layout-fixed: Predictable column widths (optional but recommended)
        -->
        <div class="table-scroll table-text-wrap">
            <table class="table-layout-fixed">
                <!-- Define column widths for predictable layout -->
                <col style="width: 8%">
                <col style="width: 15%">
                <col style="width: 25%">
                <col style="width: 30%">
                <col style="width: 12%">
                <col style="width: 10%">
                
                <thead>
                    <tr>
                        <th>#</th>
                        <th>Name</th>
                        <th>Email</th>
                        <th>Profile URL</th>
                        <th>Status</th>
                        <th>Edit</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>1</td>
                        <td>John Smith</td>
                        <td>john.smith@example.com</td>
                        <td>https://app.example.com/users/12345/profile/settings/preferences</td>
                        <td>Active</td>
                        <td><button class="button p-2 text-s1 border-radius">Edit</button></td>
                    </tr>
                    <tr>
                        <td>2</td>
                        <td>Jane Doe</td>
                        <td>jane.doe@example.com</td>
                        <td>https://app.example.com/users/67890/profile/details/history</td>
                        <td>Inactive</td>
                        <td><button class="button p-2 text-s1 border-radius">Edit</button></td>
                    </tr>
                </tbody>
            </table>
        </div>

    </div>
</body>
</html>
```

---

## Verification Checklist

Before deploying, verify your tables work correctly at these breakpoints:

### Test 1: 320px (Small phones like iPhone SE)

| Check | Expected |
|-------|----------|
| Page horizontal scroll | ❌ None (only table inside .table-scroll should scroll) |
| Table container | ✅ Has horizontal scroll if needed |
| Long text in cells | ✅ Wraps or truncates appropriately |
| Column widths | ✅ Consistent and readable |

### Test 2: 375px (Most phones like iPhone 12/13/14)

| Check | Expected |
|-------|----------|
| Page horizontal scroll | ❌ None |
| 5-6 column table | ✅ Fits or scrolls smoothly |
| Long URLs | ✅ Wrap at reasonable points |
| Touch interaction | ✅ Smooth scrolling |

### Test 3: 768px (Tablets like iPad Mini)

| Check | Expected |
|-------|----------|
| Most tables | ✅ Fit without scrolling |
| Text wrapping | ✅ Same as desktop behavior |
| Desktop experience | ✅ Not affected by mobile fixes |

---

## CSS Classes Reference

### Table Container Classes

| Class | CSS Properties | Purpose |
|-------|----------------|---------|
| `.table-scroll` | `overflow-x: auto;`<br>`-webkit-overflow-scrolling: touch;`<br>`width: 100%;` | Allow table to scroll horizontally |

### Table Layout Classes

| Class | CSS Properties | Purpose |
|-------|----------------|---------|
| `.table-layout-fixed` | `table-layout: fixed;`<br>`width: 100%;` | Fixed column widths based on first row |
| `.table-layout-auto` | `table-layout: auto;` | Auto column widths (default) |

### Table Text Wrapping Classes

| Class | CSS Properties | Purpose |
|-------|----------------|---------|
| `.table-text-wrap` | `overflow-wrap: break-word;`<br>`word-wrap: break-word;`<br>`word-break: break-word;`<br>`hyphens: auto;` | Wrap long text in table cells |
| `.table-text-nowrap` | `white-space: nowrap;` | Prevent text wrapping in table cells |

### General Text Classes

| Class | CSS Properties | Purpose |
|-------|----------------|---------|
| `.text-wrap` | `white-space: normal;`<br>`overflow-wrap: break-word;` | Normal text wrapping |
| `.text-nowrap` | `white-space: nowrap;` | Prevent text wrapping |
| `.text-break` | `overflow-wrap: break-word;`<br>`word-break: break-all;` | Force break at any character |
| `.text-truncate` | `overflow: hidden;`<br>`text-overflow: ellipsis;`<br>`white-space: nowrap;` | Truncate with ellipsis (needs width constraint) |

### Overflow Classes

| Class | CSS Properties | Purpose |
|-------|----------------|---------|
| `.overflow-auto` | `overflow: auto;` | Show scrollbars when needed |
| `.overflow-x-auto` | `overflow-x: auto;` | Horizontal scroll when needed |
| `.overflow-y-auto` | `overflow-y: auto;` | Vertical scroll when needed |
| `.overflow-hidden` | `overflow: hidden;` | Hide overflow content |
| `.overflow-scroll` | `overflow: scroll;` | Always show scrollbars |

---

## Common Pitfalls & Solutions

### Problem 1: Table still causes page scroll

**Solution:** Ensure `.table-scroll` is the direct parent of `<table>`:

```html
<!-- ❌ Wrong: extra wrapper without overflow control -->
<div class="some-other-class">
    <div class="table-scroll">
        <table>...</table>
    </div>
</div>

<!-- ✅ Correct: table-scroll directly wraps table -->
<div class="table-scroll table-text-wrap">
    <table>...</table>
</div>
```

### Problem 2: Text doesn't wrap in fixed layout

**Solution:** Make sure you're using both `.table-layout-fixed` AND `.table-text-wrap`:

```html
<!-- ❌ Missing text-wrap class -->
<div class="table-scroll">
    <table class="table-layout-fixed">...</table>
</div>

<!-- ✅ Both classes needed -->
<div class="table-scroll table-text-wrap">
    <table class="table-layout-fixed">...</table>
</div>
```

### Problem 3: Text-truncate doesn't show ellipsis

**Solution:** The element needs a width constraint:

```html
<!-- ❌ No width constraint -->
<td class="text-truncate">Very long text</td>

<!-- ✅ Has max-width constraint -->
<td style="max-width: 150px;" class="text-truncate" title="Full text here">
    Very long text that will be truncated
</td>

<!-- ✅ Or using table-layout-fixed with col width -->
<table class="table-layout-fixed">
    <col style="width: 200px">
    ...
    <td class="text-truncate">Text will truncate</td>
</table>
```

### Problem 4: Table-scroll not working on iOS

**Solution:** The `.table-scroll` class already includes `-webkit-overflow-scrolling: touch` for smooth momentum scrolling. Make sure you're using the class correctly.

---

## Browser Support

All added CSS properties have excellent browser support:

| Property | Support |
|----------|---------|
| `overflow-wrap` | All modern browsers, IE 9+ |
| `word-break` | All modern browsers, IE 5.5+ |
| `hyphens` | Chrome 55+, Firefox 43+, Safari 5.1+ |
| `table-layout: fixed` | All browsers |
| `-webkit-overflow-scrolling` | iOS 5+ (Safari on iOS) |
| `text-overflow: ellipsis` | All modern browsers, IE 6+ |

---

## Summary

For mobile-friendly tables in LittleCSS:

1. **Always wrap tables** in `.table-scroll` to prevent page-level horizontal scroll
2. **Add `.table-text-wrap`** if your tables contain URLs, filenames, or long continuous text
3. **Use `.table-layout-fixed`** with `<col>` elements for predictable column widths
4. **Consider `.text-truncate`** for limited space scenarios (add `title` for tooltip)

This approach ensures:
- ✅ Desktop experience remains unchanged
- ✅ Mobile users can scroll tables horizontally
- ✅ Long text wraps appropriately
- ✅ No unexpected page-level scrolling
