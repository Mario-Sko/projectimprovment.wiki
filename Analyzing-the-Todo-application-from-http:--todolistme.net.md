The site of the competitor's application: http://todolistme.net/

I used the Chrome DevTools

The competitor application has more feature than the OpenClassrooms Todo application. Added features are: You able to create and manage different todo list, schedule the todo to calendar dates,… .  You are able also to drag and drop the todo to an other section.  It uses also local storage.

The application uses frameworks like jquery and font libraries. It loads slowly. The result of the Audits are not so good than the results of the application of the OpenClassrooms. The results from the Audits are:
* Performance: 49
* Accessibility: 47
* Best Practices: 71
* SEO: 70

![](https://github.com/Mario-Sko/projectimprovment/blob/master/CompetitorAppImage/auditDesktop.PNG)

**The result for the Perfomance with a DSL Internet is:**
![](https://github.com/Mario-Sko/projectimprovment/blob/master/CompetitorAppImage/Performance.PNG)

**Improvement for the Performance:**
* The application should improve in the Speed Index, Time to Interactive, First CPU IDLE and and the Estimated Input Latency. 
* Besides there are optimization to speed up the page loads: Image formats like JPEG 2000, JPEG XR, and WebP often provide better compression than PNG or JPEG, which means faster downloads and less data consumption. 
*Loading JavaScript files have a high time consuming activity. Files needed to be minified and compressed. The advertisment section from Google Add Serves affects also the performance. This is loaded before the tasks from the storage.

**Improvement for the Accessiblity:**
* The Background and foreground colors should have a sufficient contrast. 
* The id-attributes on the page should be unique.Besides the <html> element should have a [lang] attribute. 

**Improvement  for the best Practices:**
* The application doesn’t use HTTPS. Thus the application is not much secure.  
* The app is used jquery Version 2.2.4. That is vulnerable and should be updated.

**SEO:**
* The application need for the responsive web design the <meta name="viewport"> tag with width or initial-scale
* The application use illegible font size. The font should be bigger.

**Progressive Web App:**
* The application should use HTTPS. It should register a service worker that controls page and start_url. 
* Viewport for Progressive Web app, too
* The application should have an address-bar theme color






