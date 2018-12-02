# Introduction
In this article, we will introduce HtmlUnit, a tool that allows us to interact with and test an HTML site programmatically, using JAVA APIs 

# HtmlUnit
HtmlUnit was originally written by Mike Bowler of Gargoyle Software and is released under the Apache 2 license.

HtmlUnit is a "GUI-Less browser for Java programs", it is intended to be used programmatically and not directly by a user. It models HTML documents and provides an API that allows you to invoke pages, fill out forms, click links, etc... just like you do in your "normal" browser. This headless browser can also deal with HTTPS security, basic HTTP authentication, automatic page redirection and other HTTP headers. It allows Java test code to examine returned pages either as text, an XML DOM, or as collections of forms, tables, and links.

* It has fairly good JavaScript support (which is constantly improving) and is able to work even with quite complex AJAX libraries, simulating Chrome, Firefox or Internet Explorer depending on the configuration used.

* It is typically used for testing purposes or to retrieve information from web sites and can also be configured to simulate specific Browser

# In Web Scraping
You don’t need to use HtmlUnit just for your own websites. It’s a browser, after all: you can use it to navigate through any web you like, send and retrieve data as needed. Fetching, parsing, storing and analyzing data from websites is the process known as web scraping and HtmlUnit can help you with the fetching and parsing parts.

# HtmlUnit vs Selenium
Selenium and HtmlUnit difference: HtmlUnit is a java based implementation of a WebBrowser without a GUI and a way to simulate a browser for testing purposes and Selenium-WebDriver makes direct calls to the browser using each browser’s native support for automation. we can see that HtmlUnit provides API without GUI possibility for automation whereas WebDriver provides internal browsers' possibilities for automation. HtmlUnit is currently the fastest and most lightweight implementation of WebDriver

# JavaScript Support 

HtmlUnit provides excellent JavaScript support, simulating the behavior of the configured browser (Firefox or Internet Explorer). It uses the Rhino JavaScript engine for the core language (plus workarounds for some Rhino bugs) and provides the implementation for the objects specific to execution in a browser.
JavaScript code is executed just like in normal browsers when the page loads or when an handler is triggered
The unit tests of some well-known JavaScript libraries are included in HtmlUnit's own unit tests

# Sources
* Link: http://htmlunit.sourceforge.net/.
* "How to" Link for JavaScript implementation: http://htmlunit.sourceforge.net/javascript-howto.html
