Below is documentation for the customizations I have made for version 2.x of the Shortlist Story Map application.

## Toggable Legend

The toggable legend consists of a container for the legend elements and a button to show/hide the legend.  The legend consists of a series on unordered lists with the name of the legend item and an image.  The name and image for each legend element are constructed by getting data from the legend properties of an Esri [Map Service](https://developers.arcgis.com/rest/services-reference/map-service.htm).

Start by adding the following `html` code as child elements within the `<div id="map">` element in **index.html** file.

```html
<!-- Custom Legend -->
<!-- Legend Button -->
<div id="customLegendBtn">
   <h3>Legend</h3>
</div>
<!-- Legend Container -->
<div id="customLegend"></div>
<!-- end Custom Legend -->
```

Within the _**app/**_ directory, there is a **jquery.shortlist-legend.css** stylesheet containing the CSS rules for the legend.  You can load this stylesheet by calling the `loadCSS()` function around line 105 of the **main-config.js** file located in the **app** directory.  You want to call `loadCSS` after the other stylesheets are loaded, but before the `loadJS()` functions are called.   

The JavaScript logic for the legend is located in the **custom-script.js** file within the _**app/**_ directory.  We will be using the `esri/request` module of the Esri JS API to make a request to the legend properties of the map service.  Our function will get the response in the `json` format, loop through the response, and create our legend.  You will call the function for each map service you want included in the legend.  

You will place the code below within the main area of the `define(["dojo/topic"], function(topic) {` part of the script, within the area with the note "Custom Javascript to be executed while the application is initializing goes here". This code is not yet compatible with Internet Explorer 11, as that web browser does not fully support ES6.  I have IE 11 compatible code in a separate [custom-scripts.js](https://github.com/pmacMaps/shortlist-storytelling-template-js/blob/master/app/custom-scripts-ie-11.js#L7) file.

```javascript
// use esri request module to fetch map service legend info
// https://developers.arcgis.com/javascript/3/jsapi/esri.request-amd.html
require(["esri/request"], function(esriRequest) {
   
   // function to get legend info in json format
   function requestLegendJson(url) {
             
   // request object
   const requestHandle = esriRequest({
      url: url,
      content: {f: "json"},
      handleAs: 'json',
      callbackParamName: 'callback'
   });           
                
   // make request
   requestHandle.then(
      function(response) {
         // legend container element
         const legendElement = $('#customLegend');                     
         
         // layers in response                        
         const layers = response.layers;
         
        // loop through each item in layers                    
        for (let item of layers) {                  
           // default layer name
           let layerName = item.layerName;
           // loop through legend properties
           for (let element of item.legend) {
              // open legend list element
              let legendContent = "<ul>";                      
              // if the label element is empty, we'll use item.layerName as the name of the legend element                        
              // if it is not, we'll use the label property of the legeng as the name for the legend element
              // you may need to update the conditional statement to work.
              if (element.label === " " || element.label === "") {
                 legendContent += `<li>${layerName}</li>`;
              } else {
                 legendContent += `<li>${element.label}</li>`;     
              }
              // create image element
              legendContent += `<li><img height=${element.height} width=${element.width} src="data:${element.contentType};base64,${element.imageData}" alt="legend icon representing ${layerName}" /></li>`;                              
              // close list element
              legendContent += "</ul>";
              // append legend item to legend
              legendElement.append(legendContent);              
           }  // end for element of item.legend                                             
        } // end for item of layers                           
     }, // end function(response)
     function(error) {
        console.warn(`Error creating legend element for url ${url}`);
        console.warn("Error: ", error.message);
        // feel free to update error reporting code
    });
   } // end requestLegendJson(url)
            
   // Map Service Legend Urls
   // create variables for the map service legend urls you want to use to construct the legend
   const someMapServiceLegendUrl = 'https://[some_domain]/arcgis/rest/services/[some_service]/MapServer/legend';
   const householdMedianIncomeLegendUrl = 'http://server.arcgisonline.com/arcgis/rest/services/Demographics/USA_Median_Household_Income/MapServer/legend';
   // fake url to see how error function is called
   const fakeLegendUrl = 'http://server.arcgisonline.com/arcgis/rest/services/Demographics/Living Index/MapServer/legend';
                        
    // call functions to get legend JSON and construct legend elements       
    requestLegendJson(someMapServiceLegendUrl);
    requestLegendJson(householdMedianIncomeLegendUrl);  
    requestLegendJson(fakeLegendUrl);
}); // end require(["esri/request"], function(esriRequest) {})
        
// Custom Legend Button
// create this element in the index.html underneath <div id="map>
const customLegendBtn = $('#customLegendBtn');       
        
// Custom Legend - add display/hide functionality to Legend button
// create <div id="customLegend> element in the index.html underneath <div id="map>
customLegendBtn.click(function() {            
   $('#customLegend').toggle();
});
```
  
We also need to control when the toggable legend button appears.  We'll use a conditional test based upon the viewport width and the desktop/mobile breakpoint for the app.  The following code is placed within the `topic.subscribe("tpl-ready", function(){});` function. 

```javascript
// Viewport Width
const viewportWidth = $(window).width();
// Custom Legend Button
const customLegendBtn = $('#customLegendBtn');

// Custom Legend - If screen width is above breakpoint, display legend button
if (viewportWidth > 768) {
   customLegendBtn.show();
} else {
   $('#mobileThemeList li.mobileTitleThemes').click(function() {
      customLegendBtn.show(); // show legend button once map is visible below breakpoint
   });
}
```

***
## Last Data Update Text

The last data update text provides a place within the header area of the app to inform users of how current the data is.  This area could also be used for other messages.  The text is placed within the appropriate header element, based upon the viewport width (above or below app breakpoint).  Additionally, if a resize event results in the map going from below to above the breakpoint, the text is added. 

Within the _**app/**_ directory, there is a **data-update.css** stylesheet containing the CSS rules for this text.  You can add this stylesheet within the `<head>` of **index.html**, or add the rules to your custom stylesheet for the app. 

The JavaScript logic for the legend is located in the **custom-script.js** file within the _**app/**_ directory.  The code is placed within the `topic.subscribe("tpl-ready", function(){});` function.  The code creates a `<span id="datUpdate>` element, and appends the element within the `#header` or `#mobileTitlePage` element, based upon the viewport on page load.  This code is not yet compatible with Internet Explorer 11, as that web browser does not fully support ES6.  I have IE 11 compatible code in a separate [custom-scripts.js](https://github.com/pmacMaps/shortlist-storytelling-template-js/blob/master/app/custom-scripts-ie-11.js#L110) file.  Below is the code:

```javascript
// Last Data Update Text
const lastDataUpdateDate = '8-30-2018' // update text to last data update date
// Element that will contain the last data update text
const dataUpdateText = `<span id="dataUpdate">Data Last Updated: ${lastDataUpdateDate}</span>`;
// Mobile title page element
const ccpaMobileTitlePage = $('#mobileIntro');
// Header Element
const ccpaHeader = $('#header');
      
// Append last data update text to appropriate element based upon viewport size
$(document).ready(function() {   
   // above breakpoint
   if ($(window).width() > 768 ) {
      ccpaHeader.append(dataUpdateText);
    } else {
      ccpaMobileTitlePage.prepend(dataUpdateText); // below breakpoint    
    }
});

// place last data update text on header if screen size changes to above breakpoint    
$(window).resize(function() {
   if ($(window).width() > 768) {
      ccpaHeader.append(dataUpdateText);
   }
});        
```

***
## More Tabs Text

When there are more tabs in the app then there is space for on the screen, there is a tab with an icon that is supposed to represent the presence of more tabs. In my opinion, it would be better to explicitly state there are more tabs.  This last customization adds the text "More Tabs" to that final tab.

The JavaScript logic for the legend is located in the **custom-script.js** file within the _**app/**_ directory.  The code is placed within the `topic.subscribe("tpl-ready", function(){});` function.  Below is the code:   

```javascript
// element that contains addtional tabs
const moreTabsAnchorElement = $('a.dropdown-toggle');

// add "More Tabs" text to tab element
// this is a personal preference. I think it is nice to let people
// know that this element contains additional tabs
moreTabsAnchorElement.append('<span>More Tabs</span>');  
```