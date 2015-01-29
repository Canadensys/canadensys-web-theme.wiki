This page is a quick explanation of how Sitemesh is working in our Spring projects.

#web.xml


#Sitemesh internals

By default, Sitemesh will use a [RequestDispatcher](http://docs.oracle.com/javaee/6/api/javax/servlet/RequestDispatcher.html) to pull the decorator(s) you declared in your sitemesh3.xml file. This allows the layout to be written in template language such as JSP or Freemarker.