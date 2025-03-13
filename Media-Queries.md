>## Media Queries
CSS media queries allow web pages to apply different styles depending on the device’s screen size, resolution, or other properties. They are a key part of responsive web design, ensuring a webpage looks good on different screen sizes.

### <u>Syntax of a Media Query</u>
A media query consists of:

1. @media keyword
2. Media type (e.g., screen, print)
3.Media features (e.g., max-width, min-width)
Basic Syntax:
```css
@media (condition) {
    /* CSS rules */
}
```

If no media type is specified in a media query, the default is `all`.
### <u>Common Media Types in CSS</u>
| Media Type | Description |
|------------|------------|
| all        | Default. Applies to all devices. |
| screen     | Used for screens (desktops, tablets, phones). |
| print      | Used for print preview and printed documents. |
| speech     | Used for screen readers (text-to-speech devices). |

### <u>Common Media Query Breakpoints</u>
Some commonly used breakpoints for responsive design:
```css
/* Extra small devices (phones) */
@media (max-width: 576px) { ... }

/* Small devices (tablets) */
@media (max-width: 768px) { ... }

/* Medium devices (laptops) */
@media (max-width: 992px) { ... }

/* Large devices (desktops) */
@media (max-width: 1200px) { ... }

```
