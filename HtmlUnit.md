# Introduction
In this article, we will introduce HtmlUnit, a tool that allows us to interact with and test an HTML site programmatically, using JAVA APIs 

# HtmlUnit
HtmlUnit was originally written by Mike Bowler of Gargoyle Software and is released under the Apache 2 license.

HtmlUnit is a "GUI-Less browser for Java programs", it is intended to be used programmatically and not directly by a user. It models HTML documents and provides an API that allows you to invoke pages, fill out forms, click links, etc... just like you do in your "normal" browser. This headless browser can also deal with HTTPS security, basic HTTP authentication, automatic page redirection and other HTTP headers. It allows Java test code to examine returned pages either as text, an XML DOM, or as collections of forms, tables, and links.

* It has fairly good JavaScript support (which is constantly improving) and is able to work even with quite complex AJAX libraries, simulating Chrome, Firefox or Internet Explorer depending on the configuration used.

* It is typically used for testing purposes or to retrieve information from web sites and can also be configured to simulate specific Browser

# In Web Scraping
You can use it to navigate through any web, send and retrieve data as needed. Fetching, parsing, storing and analyzing data from websites.


# HtmlUnit Implementation 
HtmlUnit implementation in Squirrel is available under the **HtmlScraper**.
The implementation handles portals with Javascript content and portals with pagination. Therefore, yaml files will be checked for each portal.
* For Javascript case: When loading the list of datasets, some portal provide a javascript button to click so it can load the rest of the list. In the method, the button is clicked and time out is set up for the page to load until it reached the disabled state.
* For Pagination: The list of the datasets is divided between several pages with pagination functionality. the button next of the pagination has to be clicked which has a link for the next page. In the method, the link of the "next" button is being clicked to load the next page.





# Sources
* Link: http://htmlunit.sourceforge.net/.
* "How to" Link for JavaScript implementation: http://htmlunit.sourceforge.net/javascript-howto.html
