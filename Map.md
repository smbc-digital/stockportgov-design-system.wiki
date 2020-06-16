# Map

Maps are not covered within the GOVUK Design System. Our maps use leaflet.js which mostly has its own classes which we have specific styling for. 

In order to use the map and map-popup styling you need to add the `leaflet-map` class to the root div.

## Example implementation

```html
<div id='root' class='leaflet-map'></div>
<script type='text/javascript' src='@Model.MainJSFile'></script>
<script type='text/javascript' src='@Model.VendorJSFIle'></script>
```