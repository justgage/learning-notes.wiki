
# Adding a custom button

## Step 1: Install the script on your site

If you haven't done this already, look here: https://github.com/justgage/learning-notes/wiki/Installation-instructions-for-Podium-Website-Widget

## Step 2: Setup button to launch the widget

Sometimes it's nice to link buttons on the page to a custom button.

After the website widget loads it creates a global object that you can call the `open` method on. This allows you to call it from your own code in any way you want. For a simple implementation you could just use a `onclick` event like so:

```html
<button onclick="PodiumWebChat.open()">JUST AN EXAMPLE, PLEASE STYLE ME</button>
```
**NOTE**: this is meant as an example to build your own Podium custom button, it is unstyled as is.