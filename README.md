# Filter-Web-Address

Just recently (1st Dec 2026), Google has started to append the string ```?googsrc=ai-uk``` to URL's (Web Addresses).

To remove this ~~blatant uncompetitive advertising~~, there is an add-on called "uBlock Origin".

https://github.com/gorhill/uBlock

You can strip this string from the URL's (web address) using the ```My Filters``` feature, unless you are using Google's Chrome, then you cant!

### Download uBlock Origin

Go to your browser webstore search for ```uBlock Origin```, download and install it.

### Add Custom Filter

Click on the uBlock Origin icon in your toolbar.

Click on the 3 gears icon (bottom right of the popup menu in Firefox), this opens a new tab showing the settings.

Click on the ```My Filters``` tab/button.

Add the string ```*$removeparam=googsrc``` to the next blank line. Its likely you have nothing here, so you will see 1,2,3 going down the left side. 

Once added, click the now highlighted ```Apply Changes``` button and thats it. 

You can now close the ```uBlock -- Dashboard``` tab.

Now close and reload your webbrowser, and this string wont appear any more and mess up your URL's.



![Remove Google](RemoveGoogle.jpg)


