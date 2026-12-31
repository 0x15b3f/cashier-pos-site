# cashier-pos-site
صفحة تعريفية بنظام كاشير — نقطة بيع لسطح المكتب

## Plans & pricing section

The page has a plans/pricing section (`#plans`) and a Windows download button.

**The download link lives in one place only:** `index.html`, in the `SITE_CONFIG` object
just before `</body>`:

```js
var SITE_CONFIG = {
  downloadUrl: "",   // direct GitHub Release asset URL
  fileSize: ""       // shown next to the button, e.g. "65 ميجا"
};
```

While `downloadUrl` is empty the button renders disabled ("هيتحدد مع النسخة النهائية").
Publish the installer as a GitHub Release asset on this repo and paste its direct URL:

```
https://github.com/0x15b3f/cashier-pos-site/releases/latest/download/<asset-file-name>
```
