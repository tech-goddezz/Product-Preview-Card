# Frontend Mentor - Product preview card component solution

This is a solution to the [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

* [Overview](#overview)

  * [The challenge](#the-challenge)
  * [Screenshot](#screenshot)
  * [Links](#links)
* [My process](#my-process)

  * [Built with](#built-with)
  * [What I learned](#what-i-learned)
  * [Challenges](#challenges)
  * [Continued development](#continued-development)
  * [Useful resources](#useful-resources)
* [Author](#author)

---

## Overview

### The challenge

Users should be able to:

* View the optimal layout depending on their device's screen size
* See hover and focus states for interactive elements

### Screenshot

![](./screenshot.jpg)

(Add your final desktop + mobile screenshots here)

### Links

* Solution URL: (https://github.com/tech-goddezz/Product-Preview-Card.git)
* Live Site URL: (https://product-preview-card-iota-two.vercel.app/)

---

## My process

### Built with

* Semantic **HTML5** markup
* **CSS custom properties**
* **Flexbox**
* **Responsive images with `<picture>`**
* Mobile-first workflow

---

### What I learned

This project helped me strengthen my understanding of:

* Structuring HTML with semantic tags like `<main>`, `<section>`, and `<figure>`.
* Using **flexbox** to easily switch between column (mobile) and row (desktop) layouts.
* Creating reusable design tokens with **CSS variables** for colors, spacing, and typography.
* Implementing **responsive images** (`<picture>` with `srcset`) to load different images for mobile and desktop.

A snippet I’m proud of is using CSS variables for typography and spacing:

```css
:root {
  --fs-body: 0.875rem;
  --fs-name: 2rem;
  --space-price-button: 1.25rem;
}
```

It keeps the design scalable and easy to maintain.

---

### Challenges

One of the main challenges I encountered was:

* **Handling the image radius** so it clipped correctly with the card’s border radius. I solved this by setting `overflow: hidden` on the `.card` container.
* **Responsive images**: Initially, the desktop image left whitespace below it. Switching to the `<picture>` element with `srcset` fixed this.
* **Centering the card** on mobile while preventing the image from stretching vertically too much. This was solved by letting the image scale with `width: 100%; height: auto;` and controlling max-width of the card.

---

### Continued development

In future projects, I want to continue focusing on:

* Refining **accessibility** (ARIA labels, better alt text, and heading hierarchy).
* Exploring **CSS Grid** for layout when flexbox feels restrictive.
* Practicing **clamp()** for responsive font sizing.

---

### Useful resources

* [MDN Docs - `<picture>` element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/picture) – Helped me implement responsive images properly.
* [CSS Tricks - Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) – Always a go-to when working with flexbox.
* [Frontend Mentor Slack/Community](https://www.frontendmentor.io/community) – Helpful to see how others approached the same challenge.

---

## Author

* Frontend Mentor – [@yourusername](https://www.frontendmentor.io/profile/yourusername)
* Twitter – [@yourusername](https://www.twitter.com/yourusername)

