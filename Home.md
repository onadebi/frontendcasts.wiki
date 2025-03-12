># CSS Base Variales

When starting a new project, it's recommended that common styles be defined as base properties in a `CSS` file to centralize your definitions. the purpose and advantage of this is to have a common source of reference where you can easily make, update and track changes.

<p>These variables would be defined in your `:root` (which would be your central location where all your page styling connects to).</p>

Examples of variables that can be placed here are theme colors (primary, secondary colors), font-styles, etc.

Example definition (`style.css`):
```css
:root{
  --black: #00000;
  --white: #fff;
  --onax-blue: cornflowerblue;
  --font-main: "Lato", sans-serif; /* sans-serf is defined to be the backup, if the Lato doesn't load properly or if Google is down. */
  --font-heading: "Josefin Sans", sans-serif;
  --font-mono: "Fira Mono", monospace;
}
```
>#### Accessing Base Variables
The variables defined in the `:root` can then be accessed any that is linked with the definition (either by inline or linked stylesheet) in the format below:
```css
.colors > *{
  width:50px;
  height: 50px;
  border: 5px solid var(--onax-blue);
}
``` 