![https://www.podium.com/wp-content/uploads/2015/11/podium-mobile-logo.png](https://www.podium.com/wp-content/uploads/2015/11/podium-mobile-logo.png)

# Podium WebChat Installation Instructions

## Step 1: Obtain a `<script>` from us.

In order to put the Podium's Web Chat on your website, add the code below on every page where you'd like to display the Podium Chat Widget.

```diff
<script src="https://connect.podium.com/widget.js"
   id="podium-widget"
-   data-api-token="YOUR_API_TOKEN_GOES HERE">
</script>
```

We've highlighted this line because the API token is required to have the widget show up on the page. We generally give you this script, latter it will be accessible from the settings page in Podium.

## Step 2: Place script on every page you want WebChat to show

Copy and paste it right before the closing`</body>` tag.

#### Pro Tip

Generally, most modern websites have a way to paste something on every page just by editing one file. For example, if your site uses a template that has a footer, you could just add your custom code to that footer, and then it will automatically be placed on every page.  

## What it should look like in the end

To see an example of how it should look go to <https://www.podium.com/chat> and click the bubble in the bottom right corner or tap any phone number on the page.

![image](https://user-images.githubusercontent.com/164033/38442779-a99dc498-39a6-11e8-8942-07665f7185e6.png)

*note*: _the colors and icon may vary._

Numbers should have an icon next to them and become clickable like so:

![image](https://user-images.githubusercontent.com/164033/38442772-9e23e340-39a6-11e8-8661-f342bb72c018.png)


# Questions 🤔 

Any questions or feedback can be sent to gage@podium.com