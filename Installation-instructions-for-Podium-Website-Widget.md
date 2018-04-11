![https://www.podium.com/wp-content/uploads/2015/11/podium-mobile-logo.png](https://www.podium.com/wp-content/uploads/2015/11/podium-mobile-logo.png)

# Podium WebChat Installation Instructions

In order to put the Podium's Web Chat on your website, add the code below on every page where you'd like to display the Podium Chat Widget.

```html
<script src="https://connect.podium.com/widget.js" id="podium-widget" data-api-token="c180e3180b829d22d46a01b116a474f7"></script>
```

Copy and paste it right before the closing`</body>` tag.

#### Pro Tip

Generally, most modern websites have a way to paste something on every page just by editing one file. For example, if your site uses a template that has a footer, you could just add your custom code to that footer, and then it will automatically be placed on every page.  

## What it should look like in the end

To see an example of how it should look go to <https://www.podium.com/chat> and click the bubble in the bottom right corner or tap any phone number on the page.

![image](https://user-images.githubusercontent.com/164033/38442779-a99dc498-39a6-11e8-8942-07665f7185e6.png)

*note*: _the colors and icon may vary._

Numbers should have an icon next to them and become clickable like so:

![image](https://user-images.githubusercontent.com/164033/38442772-9e23e340-39a6-11e8-8661-f342bb72c018.png)


# Adding a custom button

Sometimes it's nice to link buttons on the page to a custom button.

After the website widget loads it creates a global object that you can call the `open` method on. This allows you to call it from your own code in any way you want. For a simple implementation you could just use a `onclick` event like so:

```html
<button onclick="PodiumWebChat.open()">JUST AN EXAMPLE, PLEASE STYLE ME</button>
```
**NOTE**: this is meant as an example to build your own Podium custom button, it is unstyled as is.