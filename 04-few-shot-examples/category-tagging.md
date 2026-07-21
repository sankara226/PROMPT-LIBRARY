# Product Category Tagging

> Tags e-commerce products by category and sub-category from a title/description, instead of manual catalog entry.

## CONTEXT
I run an online store with product listings coming in from `[suppliers/a spreadsheet/a scraped feed]` that don't have consistent category tags, and I need every listing tagged for search and navigation.

## TASK
Assign each product exactly one top-level category from `[Electronics, Apparel, Home & Kitchen, Beauty, Sports & Outdoors]` and one specific sub-category within it.

## EXAMPLES
```
Product: "Men's slim-fit cotton oxford shirt, long sleeve, size M-XL"
→ Category: Apparel
→ Sub-category: Men's Shirts

Product: "Stainless steel French press coffee maker, 34oz"
→ Category: Home & Kitchen
→ Sub-category: Coffee & Tea Makers

Product: "Wireless noise-cancelling over-ear headphones, 30hr battery"
→ Category: Electronics
→ Sub-category: Headphones

Product: "Yoga mat, non-slip, 6mm thick, carrying strap included"
→ Category: Sports & Outdoors
→ Sub-category: Yoga & Pilates

Product: "Vitamin C serum with hyaluronic acid, 1oz"
→ Category: Beauty
→ Sub-category: Skincare
```

## FORMAT
```
Category: [top-level category]
Sub-category: [specific sub-category]
```

## EXPECTED RESULT
```
Category: Electronics
Sub-category: Headphones
```

## NOTES
- **Variations:** For a store with a deeper taxonomy, add a third `Attributes: [color, size, material]` field to tag facets alongside category.
- **When to use:** Bulk-tagging a supplier feed or spreadsheet import where titles are descriptive enough to imply category reliably.
- **When not to use:** Ambiguous or bundled listings ("Home office starter kit") — these need a human call or a `Multi-category: true` flag rather than a forced single tag.
