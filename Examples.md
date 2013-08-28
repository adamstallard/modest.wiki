## Contents
* [MainPage - ForumPage](#mainpage-forumpage)

<a id="mainpage-forumpage"/>
## MainPage - ForumPage
This example shows how you can reuse an outer structure (myBody) on multiple pages.  The same header and footer modules (not shown) will be applied to both pages.

__myBody.xml__
```xml
<body>
  <myHeader/>
  <div uses="content"/>
  <myFooter/>
</body>
```
__thread.xml__
```xml
<div>
  <h2 uses="title"/>
  <div uses="posts"/>
</div>
```
__post.xml__
```xml
<div>
  <h3 uses="name"/>
  <p uses="message"/>
</div>
```
__main-pre.html__
```xml
<html>
  <head>
    <include>myBody</include>
  </head>
  <myBody>
    <content>
      <p>This is main content.</p>
      <p>And this.</p>
    </content>
  </myBody>
</html>
```
__forum-pre.html__
```html
<html>
  <head>
    <include>myBody</include>
    <include>thread</include>
    <include>post</include>
  </head>
  <myBody>
    <content>
      <div id="sidebar">
         <thread dummy="true">
           <title>Fake Example Thread</title>
           <posts>
             <post>
               <name>John Doe</name>
               <message>Fake post.</message>
             </post>
           </posts>
         </thread>
       </div>
    </content>
  </myBody>
</html>
```