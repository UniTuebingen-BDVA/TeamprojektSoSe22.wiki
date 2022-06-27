# Common Design

All commonly agreed colors, fonts and font sizes are to be found and accessed using the style.css file, which should be included in the main.ts file. Below are the exact colors, fonts and font sizes used, and their respective variables. The exact colors and sizes used can be seen in the style.css file.

## Colors

Primary and secondary colors can be accessed using the following variable in your CSS: `var(--uni-color-<color><-styling>)`, where `<color>` is one of the following: `red`, `gold`, `black`. `<styling>` is one of the following: `hover`, `highlight`. 


## Fonts and Font Sizes

The primary font is Open Sans, and is accessed with `var(--uni-font)`, its color is accessed using `var(--uni-font-color)` or `var(--uni-font-color-muted)`, respectively. Likewise, the size of the font is accessed using `var(--font-size-<size>)`, where `<size>` is one of the following: `h1`, `h2`, `paragraph`. 

## Header

The header can be included using `<NussinovHeader />` in any vue template where it is imported using `import NussinovHeader from './NussinovHeader.vue'` 
in the file's script section.

## Buttons

Buttons can be included using `<UniButton :filled="boolean" :primaryColor="'<color>'" text="string" :link="'string'" />` in any vue template where it is imported using `import UniButton from './UniButton.vue'` in the file's script section. `<color>` is one of the following: `"red"`, `"gold"`, `"black"`.

## Frontpage

The site rendered using `Frontpage.vue` shall be used as the Frontpage of the Project.

## Names for Project

* Teaching Nussinov