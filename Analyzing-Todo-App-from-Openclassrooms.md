

## Results of the Analysing:

I used the Chrome DevTools in the private mode. There are no extreme test results. If the internet slower, than the page loading takes longer.  The application is written in JavaScript and the files are small. Thus, the page loads generally fast. The app doesn't have any images, font libraries, etc. It doesn't load anythings from external CDN servers or from other pages. Thus, the user’s browser must not perform a domain lookup and the page loading is faster. The load tests were made by different network speeds.  
If the user put new idem or delete items the saving and deleting are fast because there a local fake database and the information are sent to a database to server

## Results are for loading normal DSL speed, in 3G fast speed and 3G slow speed:

### Page Load - Normal Internet Speed
![](https://github.com/Mario-Sko/projectimprovment/blob/master/openClassroomsAppImage/loadingAppNormalInternet.PNG)

### Page Load - 3G Fast Internet Speed
![](https://github.com/Mario-Sko/projectimprovment/blob/master/openClassroomsAppImage/loadingApp3Gfast.PNG)

### Page Load - 3G Slow Internet Speed
![](https://github.com/Mario-Sko/projectimprovment/blob/master/openClassroomsAppImage/loadingApp3Gslow.PNG)

### Making Todos
![](https://github.com/Mario-Sko/projectimprovment/blob/master/openClassroomsAppImage/entry.PNG)

### Deleting Todos
![](https://github.com/Mario-Sko/projectimprovment/blob/master/openClassroomsAppImage/delete.PNG)

After fixing bugs the TodoListMe has better results in the audits than the competitor Todo app. Almost all categories has 100 percents. 

![](https://github.com/Mario-Sko/projectimprovment/blob/master/openClassroomsAppImage/auditDesktop.PNG)

The results are:

After bug fixing:
* Performance: 100
* Accessibility: 100
* Best Practices: 93
* SEO: 100



The Progressive Web App run not correctly.
The Progressive Web App is an ultra optimized website for mobile, able to use some features of this device, such as the camera. Users access Progressive Web App from their browser and download its content as and when browsing. 
The advantage are for example: 
* It allows to save time and money
* Users do not download all the content of Progressive Web App before using it. Thus, they access its content much faster, directly via a URL.
* It uses only a very small portion of the phone’s memory. 

The Todo app should improved with these points
* The app doesn’t responds with a 200 when offline. You should develop a service worker. Thus the app can work offline.
* The app should have:
	1. custom splash screen
	2. an address-bar theme color
* the content should be sized correctly for the viewport