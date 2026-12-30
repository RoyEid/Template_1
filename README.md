<a id="readme-top"></a>

<p align="center">
  <img src="docs/banner.svg" width="100%" alt="Leon: a one-page website in plain HTML and CSS, shown on a desktop screen, a tablet and a phone.">
</p>

<h1 align="center">Leon, a responsive one-page website</h1>

<p align="center">
  <b>A page for a small agency, built with HTML and CSS only. No framework and no JavaScript.</b>
</p>

<p align="center">
  <a href="https://royeid.github.io/Template_1/"><img alt="Live page on GitHub Pages" src="https://img.shields.io/badge/Live_page-open-10CAB7?style=flat-square&logo=github&logoColor=white&labelColor=2C4755"></a>
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-227_lines-10CAB7?style=flat-square&logo=html5&logoColor=white&labelColor=2C4755">
  <img alt="CSS3" src="https://img.shields.io/badge/CSS3-443_lines-10CAB7?style=flat-square&logo=css&logoColor=white&labelColor=2C4755">
  <img alt="Practice project" src="https://img.shields.io/badge/type-practice_project-2C4755?style=flat-square&labelColor=2C4755">
</p>

<p align="center">
  <a href="#screenshots">Screenshots</a> &nbsp;•&nbsp;
  <a href="#how-the-page-adapts">How the page adapts</a> &nbsp;•&nbsp;
  <a href="#css-techniques">CSS techniques</a> &nbsp;•&nbsp;
  <a href="#open-it">Open it</a> &nbsp;•&nbsp;
  <a href="#credits">Credits</a>
</p>

| At a glance | |
|:--|:--|
| **What it is** | One page with an intro, services, portfolio, about and contact |
| **Goal** | A full page layout written by hand, without a framework |
| **Skills shown** | CSS Grid, Flexbox, custom properties, media queries, hover menu without JavaScript |
| **See it** | [Open the live page](https://royeid.github.io/Template_1/) |

## Screenshots

<img src="docs/screens/desktop.png" width="100%" alt="Start of the page with a black and white mountain photo and the title Hello There">

## How the page adapts

The same portfolio section on three screens. The cards go from three columns to two, and then to one.

<table>
  <tr>
    <th width="56%">Desktop, 1440 px</th>
    <th width="26%">Tablet, 820 px</th>
    <th width="18%">Phone, 390 px</th>
  </tr>
  <tr valign="top">
    <td><img src="docs/screens/portfolio-desktop.png" alt="Portfolio with three cards in one row"></td>
    <td><img src="docs/screens/portfolio-tablet.png" alt="Portfolio with two cards in one row"></td>
    <td><img src="docs/screens/portfolio-phone.png" alt="Portfolio with one card in each row"></td>
  </tr>
</table>

One line of CSS does this, without a media query:

```css
grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
```

## CSS techniques

| Technique | Where |
|:--|:--|
| **Custom properties** | Two colours, one background, the section padding and the animation time are defined once in `:root` |
| **CSS Grid** | Features, services and portfolio cards |
| **Flexbox** | Header, service boxes, about section, social links |
| **Media queries** | Width of the page at 768, 992 and 1200 px, and changes for small screens |
| **Menu without JavaScript** | The menu opens when the pointer is over the icon (`:hover`) |
| **Shapes from borders** | The large coloured corner in the about section |

## Project structure

```text
Template_1/
├── index.html              The page
├── css/
│   ├── leon.css            Own styles
│   ├── normalize.css       Same start values in every browser
│   └── all.min.css         Font Awesome icons
├── images/  webfonts/      Photos and icon fonts
└── docs/                   Pictures for this README
```

## Open it

```bash
git clone https://github.com/RoyEid/Template_1.git
cd Template_1
```

Open `index.html` in a browser. There is nothing to install.

## Next steps

- [ ] Make the photos smaller. The first one is 1.6 MB.
- [ ] Add texts for the pictures (`alt`) and semantic tags such as `header` and `section`
- [ ] Open the menu with a tap or the keyboard, not only with the pointer

## Credits

The design is the practice template **[HTML and CSS Template One](https://github.com/ElzeroWebSchool/HTML_And_CSS_Template_One)**
of Elzero Web School. This version follows it closely, with other photos and portfolio cards of equal height.
Font Awesome and normalize.css keep their own licenses.

## Author

**Roy Eid**, Computer and Communication Engineering  
[GitHub](https://github.com/RoyEid) &nbsp;•&nbsp; [LinkedIn](https://www.linkedin.com/in/royeid02/) &nbsp;•&nbsp; [roy.eid02@gmail.com](mailto:roy.eid02@gmail.com)

<p align="center">
  <a href="https://github.com/RoyEid"><img src="docs/footer.svg" width="100%" alt="Roy Eid, Computer and Communication Engineering. The wire spells his name as a UART signal."></a>
</p>

<p align="right"><a href="#readme-top">Back to top</a></p>
