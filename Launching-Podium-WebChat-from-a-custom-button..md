![https://www.podium.com/wp-content/uploads/2015/11/podium-mobile-logo.png](https://www.podium.com/wp-content/uploads/2015/11/podium-mobile-logo.png)

# Launching WebChat with a custom button

Sometimes it's nice to link buttons on the page to a custom button.

## Step 1: Install the script on your site

If you haven't done this already, look here: https://github.com/justgage/learning-notes/wiki/Installation-instructions-for-Podium-Website-Widget

## Step 2: Setup button to launch the widget
After the website widget loads it creates a global object called `PodiumWebChat` that has an `open` method attached to it. This allows you to call it from your own code in any way you want. For a simple implementation you could just use a `onclick` property in HTML like so:

```html
<button onclick="PodiumWebChat.open()">JUST AN EXAMPLE, PLEASE STYLE ME</button>
```
**NOTE**: this is meant as an example to build your own Podium custom button, it is unstyled as is.

After the website widget loads clicking this button will launch the widget.