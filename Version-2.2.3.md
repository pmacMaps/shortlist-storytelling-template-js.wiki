Below is documentation for the customizations I have made for version 2.2.3 of the Shortlist Story Map application.

## Toggable Legend

The toggable legend consists of a container for the legend elements and a button to show/hide the legend.  The legend consists of a series on unordered lists with the name of the legend item and an image.  I have placed the code below as the first children of the `<div id="map">` element around line **138** of the **index.html** file.

```html
<!-- Custom Legend -->
<!-- Legend Button -->
<div id="customLegendBtn">
   <h3>Legend</h3>
</div>
<!-- Legend Container -->
<div id="customLegend">
   <ul>
      <li><!-- [Name of Layer]--></li>
      <li><img src="" alt="" /><!-- Graphic representing layer --></li>
   </ul>
   <ul>
      <li><!-- [Name of Layer]--></li>
      <li><img src="" alt="" /><!-- Graphic representing layer --></li>
   </ul>
   <!-- Use one unordered list per layer -->					
</div>
<!-- end Custom Legend -->
```

Within the _**app/**_ directory, there is a **jquery.shortlist-legend.css** stylesheet containing the CSS rules for the legend.  You can add this stylesheet within the `<head>` of **index.html**, or add the rules to your custom stylesheet for the app.  

The JavaScript logic for the legend is located in the **custom-script.js** file within the _**app/**_ directory.  The code is placed within the `topic.subscribe("tpl-ready", function(){});` function.  The code uses JQuery and shows or hides the `<div id="customLegend">` element whenever the `<div id="customLegendBtn">` is clicked, using the **toggle()** method.

I have also controlled when the legend button appears, due to differences in how the app loads above and below the breakpoint. If the viewport width is greater than 767, the legend button is shown.  Else, it is shown once the `#mobileThemeList .mobileTitleThemes` element is clicked.  Below is the code.

```javascript
// Viewport Width
var viewportWidth = $(window).width();
// Custom Legend
var customLegendBtn = $('#customLegendBtn');

// Custom Legend - If screen width is above breakpoint, display legend button
if (viewportWidth > 767) {
   customLegendBtn.show();
} else {
   $('#mobileThemeList .mobileTitleThemes').click(function() {
      customLegendBtn.show(); // show legend button once map is visible below breakpoint
   });
}        
        
// Custom Legend - add display/hide functionality to Legend button
customLegendBtn.click(function () {
   $('#customLegend').toggle(); // hide/show legend when legend button clicked
}); 
```

***
## Last Data Update Text

The last data update text provides a place within the header area of the app to inform users of how current the data is.  This area could also be used for other messages.  The text is placed within the appropriate header element, based upon the viewport width (above or below app breakpoint).  Additionally, if a resize event results in the map going from below to above the breakpoint, the text is added. 

Within the _**app/**_ directory, there is a **data-update.css** stylesheet containing the CSS rules for this text.  You can add this stylesheet within the `<head>` of **index.html**, or add the rules to your custom stylesheet for the app. 

The JavaScript logic for the legend is located in the **custom-script.js** file within the _**app/**_ directory.  The code is placed within the `topic.subscribe("tpl-ready", function(){});` function.  The code creates a `<span id="datUpdate>` element, and appends the element within the `#header` or `#mobileTitlePage` element, based upon the viewport on page load.  Below is the code:

```javascript
// Last Data Update Text
var lastDataUpdateDate = '4-19-2017' // update text to last data update date
// Element that will contain the last data update text
var dataUpdateText = '<span id="dataUpdate">Data Last Updated: ' + lastDataUpdateDate + '</span>';
// Mobile title page element
var ccpaMobileTitlePage = $('#mobileTitlePage');
// Header Element
var ccpaHeader = $('#header');

// Append last data update text to appropriate element based upon viewport size
$(document).ready(function() {
   // above breakpoint
   if (viewportWidth >= 768 ) {
      ccpaHeader.append(dataUpdateText);
   } else {
     ccpaMobileTitlePage.append(dataUpdateText); // below breakpoint    
   }
});

// place last data update text on header if screen size changes to above breakpoint    
$(window).resize(function() {
   if (viewportWidth >= 768) {
      ccpaHeader.append(dataUpdateText);
   }
});    
```