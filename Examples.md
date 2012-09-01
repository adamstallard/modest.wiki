## Contents
* [Lorem](#lorem)
* [MainPage - ForumPage](#mainpage-forumpage)

## Lorem<a id="lorem"/>
__lorem.xml__
```xml
<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Praesent euismod ultrices ante, ac laoreet nulla vestibulum adipiscing. Nam quis justo in augue auctor imperdiet. Curabitur aliquet orci sit amet est posuere consectetur.</p>
```
__example-pre.xhtml__
```html
...
<head>
  <include>lorem</include>
</head>
...
<lorem/>
...
```
__example.xhtml__
```html
...
<p class="lorem">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Praesent euismod ultrices ante, ac laoreet nulla vestibulum adipiscing. Nam quis justo in augue auctor imperdiet. Curabitur aliquet orci sit amet est posuere consectetur.</p>
...
```
## MainPage/ForumPage<a id="mainpage-forumpage"/>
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
__mainPage-pre.html__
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
__forumPage-pre.html__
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