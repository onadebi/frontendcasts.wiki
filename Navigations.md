># Website Navigation
Website navigation refers to the system of menus, links, and interactive elements that allow users to move between different sections or pages of a website easily. Good navigation enhances user experience (UX), accessibility, and SEO by making content discoverable and structured logically.

It's recommended that you use the `nav` tags when defining navigational elements, particularly top-level menus:
```html
<nav>
      <ul>
          <li><a href="#projetcs">Projects</a></li>
          <li><a href="#about">About</a></li>
          <li><a href="#">Contact</a></li>
          <li><a href="#" target="_blank">LinkedIn</a></li>
          <li><a href="#" target="_blank">GitHub</a></li>
          <li><a href="#" target="_blank">Resume</a></li>
      </ul>
</nav>
```

And for the CSS:
```css
nav{
     font-family: var(--main);
     font-weight: var(--headline);
     /* border: 1px solid green; */
}
 ul{
    display: flex;
    gap: 2rem;
    flex-flow: row wrap;/*combined <flex-direction> and <flex-wrap> */
    list-style-type: none;
}
ul > li a{
    text-decoration: none;;
}

ul > li a:hover{
    color: var(--primary);
}
```


>## Notes

### SVGs
When working with SVGs, the CSS property used to change their color is the `fill` property.
```css
nav > svg {
  fill: var(--primary);
}
```