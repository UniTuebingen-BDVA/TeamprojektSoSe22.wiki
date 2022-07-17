The following component initializes a level or stepper: <br>
`import StartButton from "/StartButton.vue"` <br>
`<StartButton :length=<Number>></StartButton>` <br>
When clicked, it will generate and display the initialized interactive table and the rendered RNA structure, with a random sequence of length `<Number>`.

## Options

`:length=<Number>` Sets the length of the randomly chosen RNA sequence, while without it, a default value of 5 will be taken. Note, that 5 <= length <= 150.

## Example

`<StartButton :length=10></StartButton>` could generate for example: <br>
![StartButtonUnclicked](https://user-images.githubusercontent.com/57258671/179368968-22eb5cf5-2a06-4062-a20e-278a2a8ef67f.jpg) <br>
![StartButtonClicked](https://user-images.githubusercontent.com/57258671/179368972-7f05f1cc-304a-41de-bb51-301f34b241e6.jpg)

