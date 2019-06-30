The competitor site http://todolistme.net/

The competitor applicadtion has more feature than the OpenClassrooms Todo application. Added features are: You able to create and manage different todo list, schedule the todo to calendar dates,… .  You are able also to drag and drop the todo to an other section.  It also uses local storage.

The result of the Audits are not so good than the results of the application of the OpenClassrooms. The results from the Audits are:
* Performance: 49
* Accessibility: 47
* Best Practices: 71
* SEO: 70

![](https://github.com/Mario-Sko/projectimprovment/blob/master/CompetitorAppImage/auditDesktop.PNG)


**Improvement for the Performance:**
* The application should improve in the Speed Index, Time to Interactive, First CPU IDLE and and the Estimated Input Latency. 
* Besides there are optimization to speed up the page loads: Image formats like JPEG 2000, JPEG XR, and WebP often provide better compression than PNG or JPEG, which means faster downloads and less data consumption. 
*Loading JavaScript files have a high time consuming activity. Files needed to be minified and compressed. The advertisment section from Google Add Serves affects also the performance. This is loaded before the tasks from the storage.

**Accessiblity:**
* The Background and foreground colors do not have a sufficient contrast. 
* The id-attributes on the page are not unique.Besides the <html> element does not have a [lang] attribute. 

**Best Practices:**
* The application doesn’t use HTTPS. 
*Besides there are JavaScript libraies with known securitz vulnerabilities.

**SEO:**
* There is no <meta name="viewport"> tag with width or initial-scale
* The application use illegible font size. Thez are too small.

**Progressive Web App:**
* The application should use HTTPS. It should register a service worke that controls page and start_url. 
* Viewport for Progressive Web app, too






