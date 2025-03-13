># CSS Base Variables

When starting a new project, it's recommended that common styles be defined as base properties in a `CSS` file to centralize your definitions. the purpose and advantage of this is to have a common source of reference where you can easily make, update and track changes.

<p>These variables would be defined in your `:root` (which would be your central location where all your page styling connects to).</p>

Examples of variables that can be placed here are theme colors (primary, secondary colors), font-styles, etc.

Example definition (`style.css`):
```css
:root{
  --black: #000000;
  --white: #fff;
  --onax-blue: cornflowerblue;
  --font-main: "Lato", sans-serif; /* sans-serf is defined to be the backup, if the Lato doesn't load properly or if Google is down. */
  --font-heading: "Josefin Sans", sans-serif;
  --font-mono: "Fira Mono", monospace;
  --base-size: 1rem;
  --scale: 1.2;
  --h1: calc(var(--h2) * var(--scale));
  --h2: calc(var(--h3) * var(--scale));
  --h3: calc(var(--h4) * var(--scale));
  --h4: calc(var(--h5) * var(--scale));
  --h5: calc(var(--h6) * var(--scale));
  --h6: var(--base-size); /* You can assign variables to variables. Only make sure they are defined before they are called. */
}
```
>#### Accessing Base Variables
The variables defined in the `:root` can then be accessed any that is linked with the definition (either by inline or linked stylesheet) in the format below:
```css

body{
  font-family: var(--font-main);
  margin: 0;
  padding: 0;
  font-size: var(--base-size);
  /*A unitless line-height scales automatically when inherited by child elements, even if their font-size differs. 
  If a child element has font-size: 20px, it will calculate line-height as 20px × 1.5 = 30px, keeping spacing proportional. */
  line-height: 1.5;
}

.mono{
  font-family: var(--font-mono);
}

h1,h2,h3,h4,h5,h6{
  font-family: var(--font-heading);
  text-transform: uppercase;
}

.colors > *{
  width:50px;
  height: 50px;
  border: 5px solid var(--onax-blue);
}

``` 
<br/>

># Notes:
If in doubt or not sure about the extent of an element, wrap it with a visible CSS border, to get a visual clue on what is causing any unexpected behavior.
>### REM
This represents relative length unit in CSS that is based on the root element's (<html>) font size. Unlike EM, which is relative to the font size of its parent element, REM always refers to the root element's font size (`html { font-size: 16px; }` by default in most browsers).

