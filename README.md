# Shopify QA Testing Checklist

A simple checklist to test a Shopify theme before going live. Written in plain English for store owners and developers.

Most theme problems are found by testing, not by guessing. Run this checklist on your theme copy before you publish, and again right after.

## Before you start

- Work on a duplicate of the live theme
- Write down your starting PageSpeed numbers (LCP, INP, CLS)
- Keep a list of the changes you made

## Pages to test

- Home page
- Collection page
- Product page (try a product with variants)
- Cart
- Search results
- Contact page and any forms
- Blog and article pages
- A page that does not exist (the 404 page)

## What to check on each page

- The page loads and looks right
- Images show and do not jump
- Links and buttons work
- Menus open and close
- Text is easy to read on mobile

## Buying flow

1. Add a product to the cart
2. Change the quantity and remove it
3. Apply a discount code, if you use them
4. Go to checkout
5. Check that shipping and price details look right

Use Shopify's test payment options for test orders. Steps change, so check the current Shopify Help Center.

## Devices and browsers

- A phone (iPhone or Android)
- A desktop browser
- At least two browsers, such as Chrome and Safari

## Apps and scripts

- Chat, popups and reviews still work
- No errors in the browser console (DevTools, Console tab)
- No app is showing twice

## Speed check

1. Run PageSpeed Insights on the key pages
2. Compare with your starting numbers
3. Note any page that got slower

## After publishing

- Open the live store and check the home page, a product and the cart
- Keep the old theme so you can switch back if needed
- Check again the next day

## Test report template

```
Store:
Date:
Theme copy name:

Pages tested:
Devices tested:

Problems found:
1.
2.

Fixed: Yes / No
Owner approved: Yes / No
```

## Safe workflow

Never edit your live theme first.

1. Duplicate the live theme.
2. Make changes on the copy.
3. Test before and after.
4. Publish only after the store owner approves.

Shopify can change its admin and checkout over time. Check the Shopify Help Center for current steps.

## Want me to test your theme?

I fix slow Shopify stores on a theme copy, so your live store stays safe.

Message me on Upwork with your store link:
https://www.upwork.com/freelancers/~0146d6116bf5ce755f
