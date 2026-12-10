# Embedding the map

Copy this responsive embed code into your website. It uses the published map URL and automatically adjusts the iframe height.

```html
<iframe title="Influenza vaccination rate among people aged 65 and over" aria-label="Map" id="map-influenza-vaccination" src="https://map-influenza-vaccination.netlify.app/?view=fullscreen&amp;lang=en" scrolling="no" frameborder="0" style="width: 0; min-width: 100% !important; border: none;" height="624"></iframe>
<script type="text/javascript">
window.addEventListener("message", function (event) {
  if (event.origin !== "https://map-influenza-vaccination.netlify.app") return;
  var height = Number(event.data && event.data.height);
  if (Number.isFinite(height) && height > 0) {
    document.getElementById("map-influenza-vaccination").height = height + "px";
  }
}, false);
</script>
```

The default language is English (`lang=en`). For German, change it to `lang=de`; other supported language codes can be used in the same way.
