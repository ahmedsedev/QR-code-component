# Frontend Mentor - QR code component solution

This is a solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

**Note: Delete this note and update the table of contents based on what sections you keep.**

## Overview

### Screenshot

![](/design/screenshot.JPG)

### Links

- Solution URL: [Add solution URL here](https://your-solution-url.com)
- Live Site URL: [Add live site URL here](https://ahmedsedev.github.io/QR-code-component/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox

### What I learned

Building this component helped me practice semantic HTML structure, Flexbox
centering, and responsive sizing without breaking on narrow viewports:

```html
<main class="container">
  <div class="card">
    <img
      class="qr-img"
      src="./images/image-qr-code.png"
      alt="QR code linking to Frontend Mentor"
    />
    <h1>Improve your front-end<br />skills by building projects</h1>
    <p>
      Scan the QR code to visit Frontend Mentor and take your coding skills to
      the next level
    </p>
  </div>
</main>
```

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: "Outfit", sans-serif;
  font-weight: 400;
  min-height: 100vh;
  background-color: hsl(212, 45%, 89%);
}

.container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  padding: 24px;
}

.card {
  width: 100%;
  max-width: 320px;
  display: flex;
  flex-direction: column;
  align-items: center;
  background-color: hsl(0, 0%, 100%);
  padding: 16px 16px 40px;
  border-radius: 20px;
  text-align: center;
}

.qr-img {
  display: block;
  width: 100%;
  aspect-ratio: 1/1;
  object-fit: cover;
  border-radius: 20px;
  margin-bottom: 24px;
}

h1 {
  color: hsl(218, 44%, 22%);
  font-size: 22px;
  line-height: 26px;
  margin-bottom: 16px;
  font-weight: 700;
  max-width: 256px;
}

p {
  color: hsl(216, 15%, 48%);
  font-size: 15px;
  line-height: 21px;
  font-weight: 400;
  letter-spacing: 0.2px;
  max-width: 256px;
}

@media (max-width: 375px) {
  .container {
    padding: 16px;
  }

  .card {
    width: 100%;
  }
}
```

## Author

- Github - [ahmedsedev](https://github.com/ahmedsedev)
- Frontend Mentor - [@ahmedsedev](https://www.frontendmentor.io/profile/ahmedsedev)
