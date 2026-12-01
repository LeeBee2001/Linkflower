<p align="center">
  <img src="icon.png" alt="Linkflower Logo" width="100" />
</p>

<h1 align="center">Linkflower</h1>

<p align="center">
  <strong>A lightweight, single-file link page for all your socials in one place.</strong>
</p>

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/html5/html5-plain.svg" height="50"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/css3/css3-plain.svg" height="50"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/javascript/javascript-plain.svg" height="50"/>
</p>

---

## About

**Linkflower** is a minimal link-in-bio page that bundles your profile, social accounts, and important links into one clean, mobile-friendly site. It is a single HTML file with no frameworks, no build step, and no dependencies, so it can be hosted anywhere.

- Light and dark mode, following the device setting
- Built-in icon set for common platforms, or your own image files
- Links managed in one simple list
- Accessible: keyboard focus styles and reduced-motion support

---

## Getting Started

1. Download `links.html` and rename it to `index.html`.
2. Add your profile picture as `profile.jpg` next to the file (or change the path in the `<img>` tag).
3. Edit your name, bio, and footer text in the HTML.
4. Edit the `LINKS` list in the script at the bottom of the file.
5. Upload the file to any static host, such as GitHub Pages, Netlify, or Cloudflare Pages.

---

## Configuring Links

Each entry in the `LINKS` array supports the following fields:

| Field      | Description                                         |
| ---------- | --------------------------------------------------- |
| `title`    | Headline of the button                              |
| `subtitle` | Small line below the headline (optional)            |
| `url`      | Target URL (`https://…`, `mailto:…`, `tel:…`)       |
| `icon`     | Name of a built-in icon                             |
| `image`    | Your own image file, used instead of `icon`         |
| `color`    | Icon background (hex value or CSS gradient)         |
| `active`   | Set to `false` to hide the link temporarily         |

Example:

```js
{
  title: "Instagram",
  subtitle: "@yourname",
  url: "https://instagram.com/yourname",
  icon: "instagram",
  color: "linear-gradient(45deg, #f9ce34, #ee2a7b 55%, #6228d7)"
}
```

### Available Icons

`instagram` · `youtube` · `website` · `film` · `link` · `mail` · `phone` · `chat` · `help` · `calendar` · `document` · `download` · `survey` · `group` · `news` · `photo` · `music` · `book` · `location` · `heart` · `star`

---

## Customization

Colors, spacing, and shadows are defined as CSS variables at the top of the stylesheet. Change the values in `:root` for the light theme and in the `prefers-color-scheme: dark` block for the dark theme.

---

<p align="center">
  Built by <strong>LB</strong>
</p>
