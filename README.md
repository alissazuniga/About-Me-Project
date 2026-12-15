# About Me — Alissa Zuniga

**Live page:** [alissazuniga.github.io/About-Me-Project](https://alissazuniga.github.io/About-Me-Project/)

## Description

This About Me website introduces Alissa Zuniga, a student at Raritan Valley Community College who is learning web development and enjoys graphic design, digital art, drawing, painting, and video games. The goal is to create a personal, welcoming page while practicing the building blocks of a multi-section website with HTML and CSS.

The **Bio** section introduces the site’s author and uses a styled avatar. The **Hobbies** section expands on personal interests in art, games, movies, and music. Together, these two sections contain more than 250 words. The **Photo Gallery** displays images with captions and descriptive alternative text; its responsive grid and hover treatment demonstrate how CSS can organize visual content on different screen sizes. The **Blog** section features a researched article about CSS animations, with styled visual examples, code samples, and a reduced-motion option. A **Video** section embeds a preview of the website from YouTube. The **Contact Me** section offers a form with labeled name, email, phone, and message fields, follow-up options, and a CAPTCHA.

An in-page navigation bar links visitors to the main sections. The AZ monogram is used as the site logo and SVG favicon, and the footer links to the project’s GitHub repository. CSS styles the page’s colors, typography, navigation, gallery, video, and contact form, with media queries that adapt the layout for phone, tablet, and desktop screens. Together, these sections provide hands-on practice with HTML structure, links, images, captions, forms, embedded media, CSS selectors, responsive layout, and accessibility details such as labels and image descriptions.

The final touches focus on making the content easier to read, keeping the gallery tidy, and making the design adapt to different screen sizes. I will continue checking color contrast, keyboard navigation, image descriptions, and image credits as the site develops.

## Design Documentation

### Design choices and skills

| Section or feature | Design choice | Skills practiced |
| --- | --- | --- |
| Navigation | A colored header with links to page sections and an accessible mobile toggle | Navigation, anchor links, ARIA state, keyboard interaction, and responsive CSS |
| Logo and favicon | An AZ monogram in the site colors, reused as the SVG favicon | SVG graphics, image alternatives, and browser icons |
| Bio | A personal introduction with a styled avatar | Headings, paragraphs, responsive layout, and image alternative text |
| Hobbies | An expanded description of personal interests | Semantic lists, content writing, and CSS selectors |
| Photo Gallery | Captions, descriptive alternatives, a responsive grid, and a hover effect | Images, captions, grid, transitions, and media queries |
| Blog | A 500+ word CSS animation article with visual demos and code examples | Research, citations, article structure, keyframes, and reduced-motion accessibility |
| Video | An embedded site preview with a caption | Embedded media and responsive layout |
| Contact Me | A labeled form with several input types | Forms, labels, input types, and external services |

### Navigation bar

The navigation links connect directly to the Bio, Photo Gallery, Blog, and Contact Me sections on this page. On smaller screens, the **Menu** button opens and closes the links. Its accessible label and `aria-expanded` value update with the menu state; visitors can use the keyboard to activate it, press Escape to close it, or select a link to navigate. On wider screens, the links remain visible in a horizontal bar. The menu enhancement is enabled by JavaScript, so the links stay visible if JavaScript is unavailable.

### Color scheme

These are the main colors currently defined in the CSS. The swatches are visual approximations; the listed HEX and RGB values are exact.

| Swatch | Use | HEX | RGB |
| --- | --- | --- | --- |
| 🟪 | Main page background (fuchsia) | `#DA10AE` | `rgb(218, 16, 174)` |
| 🟨 | Main text (`bisque`) | `#FFE4C4` | `rgb(255, 228, 196)` |
| 🟣 | Navigation and footer | `#B3088C` | `rgb(179, 8, 140)` |
| 🟦 | Alternating hobby-list background | `#1C0EBC` | `rgb(28, 14, 188)` |
| 🟩 | Alternating hobby-list text | `#0BF70B` | `rgb(11, 247, 11)` |
| 🟥 | Gallery border | `#B30808` | `rgb(179, 8, 8)` |
| 🟪 | Contact form button | `#7048A8` | `rgb(112, 72, 168)` |
| 🟪 | Contact form button hover | `#54347F` | `rgb(84, 52, 127)` |
| ⬜ | Contact form panel | `#F5F0FF` | `rgb(245, 240, 255)` |

### Citations

- [Google Fonts](https://fonts.google.com/) supplies the Irish Grover and Unkempt font files referenced by the page.
- The page embeds a [YouTube video preview](https://www.youtube.com/watch?v=dGrSLUbqTxE); the video and its rights belong to its creator.
- The contact form uses [Web3Forms](https://web3forms.com/) to process submissions.
- The AZ monogram logo was created for this project. The repository does not identify the creator or source of the avatar illustration or gallery photos. If any were not created by the author, add their creator, source, and license here.
- MDN contributors, [Using CSS animations](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Animations/Using), for animation properties, timing, and keyframes.
- MDN contributors, [`@keyframes`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@keyframes), for defining animation steps.
- MDN contributors, [`prefers-reduced-motion`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion), for respecting a visitor’s motion preference.

## License

Original writing and original design in this project are © 2026 Alissa Zuniga. All rights reserved; no license is granted to reuse them. Third-party media, fonts, and services remain subject to their respective owners’ terms and licenses.
