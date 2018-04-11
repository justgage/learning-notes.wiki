![https://www.podium.com/wp-content/uploads/2015/11/podium-mobile-logo.png](https://www.podium.com/wp-content/uploads/2015/11/podium-mobile-logo.png)

# Launching WebChat with a custom button

Sometimes it's nice to launch Podium's webchat from a custom button such as this:

![image](https://user-images.githubusercontent.com/164033/38642961-edd1aada-3d98-11e8-9fc1-9767a1d81063.png)

# ⚠️ Word of Warning

This is a way to __build your own custom solution__. We recommend that people use our default implementation of the floating bubble that looks like this:

![image](https://user-images.githubusercontent.com/164033/38442779-a99dc498-39a6-11e8-8942-07665f7185e6.png)

**protip**: 👩‍🎨 The color and the icon of this bubble are customizable if you talk to us.

However for those that want to add **additional buttons** to their website this API allows they to do that.

# Installation Instructions

## Step 1: Install the script on your site

If you haven't done this already, look here: https://github.com/justgage/learning-notes/wiki/Installation-instructions-for-Podium-Website-Widget

## Step 2: Setup button to launch the WebChat
After the WebChat script loads it creates a global object called `PodiumWebChat` that has an `open` method attached to it. This allows you to call it from your own code in any way you want. 

### Example

if you have a button that looked like this:

```html
<button>JUST AN EXAMPLE, PLEASE STYLE ME</button>
```

You could make it launch WebChat by adding `PodiumWebChat.open()` like this:

```diff
- <button>
+ <button onclick="PodiumWebChat.open()">
      JUST AN EXAMPLE, PLEASE STYLE ME
  </button>
```
⚠️**NOTE**: this is meant as an example to build your own Podium custom button, it is unstyled as is.

After the website Web Chat script loads clicking this button will launch the widget.


# Questions 🤔 

Any questions or feedback can be sent to gage@podium.com