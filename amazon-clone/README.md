# Amazon Clone: Web Storefront

A front-end copy of the Amazon.in homepage, built with plain HTML, CSS and JavaScript.

![Homepage](../docs/images/web-home.jpg)

## Features

- Hero banner that advances every two seconds, with previous and next buttons
- Slide-out category menu
- Product category cards
- "Today's Deals" carousel

## Run it

The page uses JavaScript modules, so serve it locally rather than opening the file directly:

```bash
python -m http.server 5500
```

Then visit <http://localhost:5500>.

## Change the deals

Edit the list in `todayDeal.js`. Each deal looks like this:

```js
{
    img: "https://example.com/image.jpg",
    discount: 32,
    DealOfDay: "Deal of the Day",
    desc: "Short description"
}
```

See the [main README](../README.md) for the rest of the repository.
