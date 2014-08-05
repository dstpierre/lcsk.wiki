# Adding the visitor chat box to your pages

LCSK display a small box on the bottom-right of pages from which your visitors can ask for help.

You'll need the following script tags for the chat box to appear.

```html
<script src="/lcsk/assets/js/jquery-2.1.1.min.js" type="text/javascript"></script>
<script src="/lcsk/assets/js/jquery.signalR-2.1.1.min.js" type="text/javascript"></script>
<script src="/signalr/hubs" type="text/javascript"></script>
<script src="/lcsk/chat.js" type="text/javascript"></script>
```

The important part here is that you need a reference to jQuery before adding the script tag of SignalR.

Once you have added those tags, a small chat box will be displayed on the bottom-right of the page.