## Contents
* [Lorem](#lorem)
* [Root/Forum](#root-forum)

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
## Root/Forum<a id="root-forum"/>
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
  <h1 uses="title"/>
  <div uses="posts"/>
</div>
```
__root.html__
```xml
<html>
  <head>
    <include>myBody</include>
  </head>
  <myBody>
    <content>
      ...
    </content>
  </myBody>
</html>
```
__forum.html__
```html
<html>
  <head>
    <include>myBody</include>
    <include>
  </head>
  <myBody>
    <content>
      <div id="sidebar">
         <thread dummy="true">
           <title>Fake Example Thread</title>
           <posts>
             <p class="post">I like it.</p>
           </posts>
         </thread>
       </div>
    </content>
  </myBody>
</html>
```