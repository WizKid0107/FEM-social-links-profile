# Frontend Mentor - Social links profile solution

This is my solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ).

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![](assets/images/FEM-Social-links.png)

### Links

- Solution URL: [https://www.frontendmentor.io/solutions/social-links-profile-using-semantic-html-and-flexbox-v-R5sLrc-9]
- Live Site URL: [https://wizkid0107.github.io/FEM-social-links-profile/]

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow

### What I learned

This project helped me understand semantic HTML better. I originally used a heading for the location because it came after the `h1`, but I learned that headings should introduce new sections. Since the location is just information about Jessica, a paragraph made more sense.

```html
<h1>Jessica Randall</h1>
<p>London, United Kingdom</p>
````

I also learned more about how parent and child elements work in CSS. The social links are inside a `ul`, and giving the list `width: 100%` allowed the links inside it to fill the available space correctly.

```css
.social-links {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}
```

Another important thing I learned was that anchor tags are inline by default. To make the links behave more like buttons, I used `display: block`.

```css
a {
  display: block;
}
```

### Continued development

I want to keep improving my understanding of responsive layouts, especially when to use fixed sizes, `width: 100%`, `max-width`, and when the parent element should control the layout.

I also want to keep practicing semantic HTML so I can choose elements based on meaning instead of appearance.

### Useful resources

* [MDN Web Docs](https://developer.mozilla.org/) - Helpful for checking HTML and CSS concepts.
* [Frontend Mentor](https://www.frontendmentor.io/) - Great for practicing layouts and building real projects.

### AI Collaboration

I used ChatGPT during this project to help review my HTML and CSS, understand semantic HTML choices, and debug layout issues.

The most helpful part was using AI as a mentor instead of just asking for answers. I used it to understand why certain choices worked, like changing the location from a heading to a paragraph, using a list for the social links, and fixing the button layout by understanding how parent and child widths work.

## Author

* Frontend Mentor - [@Wizkid0107](https://www.frontendmentor.io/profile/WizKid0107)

