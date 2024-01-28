# Context Menu Magic: A Dynamic Script

## Introduction

Welcome to the world of **Context Menu Magic**! This script, designed to enhance user interactions, introduces a dynamic context menu feature. Crafted by the talented developer **Subham Mandal**, this script ensures a seamless and intuitive browsing experience.

## Overview

### The Contextual Wonder

The script takes advantage of the `contextmenu` event, intercepting the default browser context menu. When triggered, the script displays a customized menu, providing users with a context-sensitive interface. This feature is particularly useful for web applications where right-click functionality needs a touch of personalization.

```javascript
document.addEventListener("contextmenu", function (event) {
    event.preventDefault();

    let menu = document.getElementById("menu");
    menu.style.display = "block";

    // Calculate the adjusted position accounting for scroll
    let scrollX = window.pageXOffset || document.documentElement.scrollLeft;
    let scrollY = window.pageYOffset || document.documentElement.scrollTop;
    var posX = event.clientX + scrollX;
    var posY = event.clientY + scrollY;

    menu.style.left = posX + "px";
    menu.style.top = posY + "px";
});

document.addEventListener("click", function (event) {
    var menu = document.getElementById("menu");
    menu.style.display = "none";
});
```

### Mobile Menu Mastery

To add a touch of mobile responsiveness, the script introduces a mobile menu feature. The `sidemenuopen` function toggles between the mobile menu and the regular side menu, providing a smooth transition for users on various devices.

```javascript
function sidemenuopen() {
    document.getElementById("menumobile").style.display = 'block';
    document.getElementById("sidemenu").style.display = 'none';

    setTimeout(function () {
        document.getElementById("menumobile").style.display = "none";
        document.getElementById("sidemenu").style.display = 'block';
    }, 3000);
}
```

## Usage Instructions

- **Context Menu**: Right-click on elements to trigger the context menu and explore additional options.
- **Mobile Menu**: Click on the menu icon to toggle between the mobile menu and the regular side menu.

## Conclusion

Experience the fluidity of **Context Menu Magic** in action! This script, crafted by the ingenious **Subham Mandal**, brings a touch of sophistication to your web applications. Embrace the power of context-sensitive interactions and ensure a delightful user experience.

Feel free to connect with Subham Mandal for any questions or customization needs related to this script. Elevate your website's user interface with the magic of context menus!