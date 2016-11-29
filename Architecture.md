Welcome to the egtib-ubbse2016 **Architecture** wiki!
The following document, with its diagram was created for the purpose of the Software Engineering homework, and also for anyone who wants to know how our project is working.

Our project will be a web application with the following components(it may change):
* Client side: chrome browser(Javascript, JQuery, PaperJS, css3, Bootstrap, HighCharts)
* Back-end - server side: Node.js(with Express module and Nunjucks template engine)<br>

The communication between these two will he http based for the webpages and Rest based for any information that will be displayed without reloading the webpage.<br>

Communication diagram<br>
[[images/Communication.png]]

<br>UML diagram<br>
[[images/Architecture.png]]

Big decisions during our work:<br>
1. How do we want to realize this project(web, mobile, desktop, etc.): Web App<br>
2. In what language do we work on the server: Node.js<br>
3. What template engine do we use: Nunjucks<br>
4. How do we display a voronoi graph: PaperJS<br>
5. What Front end technology do we use: JQuery, CSS3, Bootstrap, HTML5, HighCharts<br>
6. What Communication type do we use: REST<br>