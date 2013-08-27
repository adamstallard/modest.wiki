## Contents
* [Basic Modest](#basic-modest)
    * [The ``modest`` command](#the-modest-command)
    * [Grunt-modest](#grunt-modest)
    * [The ``head`` section](#the-head-section)
    * [Compiling modest html files](#compiling-modest-html-files)
        * [Directory structure](#directory-structure)
        * [Demo elements](#demo-elements)
    * [Using modest in javascript](#using-modest-in-javascript)
        * [Functions](#functions)
             * [``render``](#render)
             * [``data``](#data)
             * [``remoteData``](#remoteData)
    * [Command-line options](#command-line-options)
* [Creating Modules](#creating-modules)
    * [Module files](#module-files)
    * [Module parameters](#module-parameters)
        * [Simple parameters](#simple-parameters)
        * [Multiple parameters](#multiple-parameters)
        * [Unused parameters](#unused-parameters)
        * [Placeholder parameters](#placeholder-parameters)
        * [Attribute parameters](#attribute-parameters)
        * [Passthrough parameters](#passthrough-parameters)
        * [Root parameters](#root-parameters)
    * [Dependent elements](#dependent-elements)
        * [Plus parameters](#plus-parameters)
        * [Minus parameters](#minus-parameters)
    * [Module comments](#module-comments)
        * [Parameter declarations](#parameter-declarations)
* [Loading Data](#loading-data)
    * [Html tags](#html-tags)
    * [The ``data`` attribute](#the-data-attribute)
    * [The ``remotedata`` attribute](#the-remotedata-attribute)
* [Preprocessing Javascript](#preprocessing-javascript)

## Basic Modest<a id="basic-modest"/>
Modest can be used by simply downloading [modest-preview.js](https://raw.github.com/goalzen/modest/master/lib/modest-preview.js) and including it in the ``head`` of an html file (before jquery).  The rest of the file can be written in modest html.  When the file is loaded in a browser or an ide window, it will display as it would as if it were compiled.

Once you are ready to deploy to production, modest compiles into regular html.  To do that, install the modest node package.

1. [Install node.js](http://nodejs.org/#download)
2. Install modest ``npm install -g modest``

### The ``Modest`` Command<a id="the-modest-command"/>
```bash
cd <directory>
modest
```
or
``modest <dir1> <dir2> ...`` will prepare one or more directories for use with modest by copying the "modest-preview.js" script into that directory.  It will also compile any files ending in ``-pre`` (plus an optional extension).  For example, ``index-pre.html`` (modest html) would become ``index.html`` (regular html).

### Grunt-modest<a id="grunt-modest"/>

[Grunt-modest](https://github.com/goalzen/grunt-modest) is an alternative to using the ``modest`` command.

### The ``head`` section<a id="the-head-section"/>
Modules are included in the head after jquery and modest-preview.js, using ``<include><include/>`` tags.  The name of the module (with an optional .xml at the end) goes between the tags.  The optional ``path`` attribute gives the relative location of the module (default is the current location).  ``client="true"`` indicates that this module will be available to client-side javascript.  (See [Using modest in javascript](#using-modest-in-javascript).)

The ``head`` section of a modest html file (a ``-pre`` file) might look like this, with jquery (required) included first, then ``modest-preview.js`` and finally some ``include``d modules.
```html
...
<html>
  <head>
    <script src="http://ajax.googleapis.com/ajax/libs/jquery/1/jquery.min.js"></script>
    <script src="modest-preview.js"></script>
    <include path="modules" client="true">animal</include>
  </head>
...
```
### Compiling modest html files<a id="compiling-modest-html-files"/>
Compiling a directory will create a javascript file called ``modest.js`` that includes compiled versions of any modules that had ``client="true"`` in their include tags.  A ``<script>`` tag referencing ``modest.js`` will be automatically added to the compiled files (after the body tag) so that any javascript included by the compiled files can use the modules.  The ``modest-preview.js`` ``<script>`` tag will be cleaned out, and the compiled html files will be placed next to the ``-pre`` files.

#### Directory Structure<a id="directory-structure"/>
Since a single ``modest.js`` file is created per directory, directories should be organized so that html files using the same modules are located in the same directory.

#### Demo Elements<a id="demo-elements"/>
An element marked with the attribute ``demo`` will be included in previews, but excluded from compilation.  This lets designers see how programmatically-added elements would look--and communicate this to developers--without having to know about or create helper functions.

__example-pre.html__
```html
...
<ul id="searchresults"/>
  <searchresult demo/>
    <title>Goalzen</title>
    <url>www.goalzen.org</url>
    <description><lorem/><description/>
  </searchresult>
</ul>
...
```
__example.html__
```html
...
<ul id="searchresults"/>
</ul>
...
```
### Using Modest in Javascript<a id="using-modest-in-javascript"/>
Modest modules and the ``modest`` class with its functions are available to any javascript run in the same context as either ``modest-preview.js`` or ``modest.js``.  They are also available to any [preprocessed javascript](#preprocessing-javascript).

On the client-side (using ``modest.js``), only modules that had the ``client`` attribute set to ``true`` in their ``include`` tag are available.

#### Functions<a id="functions"/>

#### ``render``<a id="render"/>
To render a modest module in javascript, use the ``modest.render()`` function.
```javascript
var out = modest.render('animal');
```
If the module takes parameters, supply them as an object.
```javascript
var out = modest.render('animal', { name: "Lion", weight: "250 kg (550 lb)" });
```
#### ``data``<a id="data"/>
To load local data, use ``modest.data()``.
```javascript
var out = modest.render('animal', modest.data('cow.json'));
```
``modest.data()`` will use node.js if it is run as [preprocessed javascript](#preprocessing-javascript), and jquery otherwise.

#### ``remoteData``
To load remote data, use ``modest.remoteData(_url_)``.

### Command-line Options<a id="command-line-options"/>
To see what options are available to the modest command, type
```bash
modest --help
```
## Creating Modules<a id="creating-modules"/>

### Module Files<a id="module-files"/>
Modules are xml files with an ``.xml`` extension.  They are included in modest html files using ``<include></include>`` tags.  (The ``.xml`` extension is optional in the include tags.)  If they are in a different location than the html file, specify the relative location with the ``path`` attribute.

The content of the module will be substituted whenever a tag with its name is used in modest html.

__hello.xml__
```xml
<p>Hello World.</p>
```
__main-pre.html__
```html
...
<hello/>
...
```
Would be rendered as

__main.html__
```html
...
<p class="hello">Hello World.</p>
...
```
The name of the module is added as a class to its root element.  This makes it easy to find in javascript or css.

### Module Parameters<a id="module-parameters"/>
Parameters can be handled in different ways, always with the ``uses`` attribute

#### Simple Parameters<a id="simple-parameters"/>
The simplest use of a parameter is a straight-forward substitution of element content with parameter content.

__person.xml__
```xml
<p>A person named <span uses="name"/>.</p>
```
__example-pre.html__
```html
...
<person>
  <name>Bob</name>
</person>
...
```
__example.html__
```html
...
<p class="person">A person named <span class="name">Bob</span>.</p>
...
```
The name of the parameter is added as a class to the element that replaced it.

#### Multiple Parameters<a id="multiple-parameters"/>
The same parameter can be substituted in multiple places.

__person.xml__
```xml
<div>
  <h1 class="title" uses="name"/>
  <p><span class="description" uses="name"/> is <span uses="age"/> years old.</p>
</div>
```
__example-pre.html__
```html
...
<person>
  <name>Bob</name>
  <age>24</age>
</person>
...
```
__example.html__
```html
...
<div class="person">
  <h1 class="title name">Bob</h1>
  <p><span class="description name">Bob</span> is <span class="age">24</span> years old.</p>
</div>
...
```
Here, extra (optional) classes were added to the module elements to make it easier to find the different instances of "name."

#### Unused Parameters<a id="unused-parameters"/>
Elements representing unused parameters are omitted from the output.

__animal.xml__
```xml
<div>
  <h1 uses="name"/>
  <p uses="weight"/>
</div>
```
__example-pre.html__
```html
...
<animal>
  <name>Frog</name>
</animal>
...
```
__example.html__
```html
...
<div class="animal">
  <h1 class="name">Frog</h1>
</div>
...
```
See [Dependent Elements](#dependent-elements).

#### Placeholder Parameters<a id="placeholder-parameters"/>
Parameters can be left blank so they can be used a placeholders and filled in later.

__animal.xml__
```xml
<div>
  <h1 uses="name"/>
  <p uses="weight"/>
</div>
```
__example-pre.html__
```html
...
<animal id="frog">
  <name>Frog</name>
  <weight/>
</animal>
...
```
__example.html__
```html
...
<div class="animal" id="frog">
  <h1 class="name">Frog</h1>
  <p class="weight></p>
</div>
...
```
__addWeights.js__
```javascript
...
$('#frog .weight').html(animals['frog'].weight);
...
```
See [Dependent Elements](#dependent-elements).

#### Attribute Parameters<a id="attribute-parameters"/>
Attributes of module elements can also receive parameters.

__animal.xml__
```xml
<div>
  <a uses="name href=url"/>
</div>
```
__example-pre.html__
```html
...
<animal>
  <name>Frog</name>
  <url>"http://en.wikipedia.org/wiki/Frog"</url>
</animal>
...
```
__example.html__
```html
...
<div class="animal">
  <a class="name" href="http://en.wikipedia.org/wiki/Frog">Frog</a>
</div>
...
```
When defining a module, multiple parameters can be used for an element's attributes, and one parameter can be used for its content.  Attribute parameters are of the form ``attribute=parameter``.  The content parameter is the one parameter that doesn't have an equals sign.  The content parameter and the attribute parameters are supplied to the same ``uses`` parameter, separated by spaces.

For example:
```html
<input type="checkbox" uses="name=category value=selection description"/>
```

#### Passthrough Parameters<a id="passthrough-parameters"/>
Passthrough parameters make it easy to forward parameters to inner modules.

__infoForm.xml__
```xml
<div>
  <p>Here is the contact information for <span uses="name"/></p>
  <contact>
    <name uses="name"/>
    <cell uses="number"/>
  </contact>
</div>  
```
__contact.xml__
```xml
<div>
  <p>Name: <span uses="name"/></p>
  <p>Cell: <span uses="cell"/></p>
</div>
```
__example-pre.html__
```html
...
<infoForm>
  <name>Jim Bob</name>
  <number>123-456-7890</number>
</infoForm>
...
```
__example.html__
```html
...
<div class="infoForm">
  <p>Here is the contact information for <span class="name">Jim Bob</span></p>
  <div class="contact">
    <p>Name: <span class="name">Jim Bob<span/></p>
    <p>Cell: <span class="cell number">123-456-7890</span></p>
  </div>
</div> 
...
```
The replaced element receives a class from each parameter it passes through.

#### Root Parameters<a id="root-parameters"/>
Parameters can be applied to the root element of a module

__myLink.xml__
```xml
<a uses="display href=url"/>
```
__example-pre.html__
```html
...
<myLink>
  <display>go here</display>
  <url>http://some_rad-site.com</url>
</myLink>
...
```
__example.html__
```html
...
<a class="myLink display" href="http://some_rad-site.com">go here</a>
...
```
In this case, both the module name and the parameter name are added as classes to the replaced element.

### Dependent Elements<a id="dependent-elements"/>
Module elements can be displayed depending on the existence of a parameter.

#### Plus Parameters<a id="plus-parameters"/>
A plus parameter causes an element to be displayed only if that parameter is supplied.

__contact.xml__
```xml
<div>
  <p>Name: <span uses="name"/></p>
  <p uses="+cell">Cell: <span uses="cell"/></p>
</div>
```
#### Minus Parameters<a id="minus-parameters"/>
A minus parameter causes an element to be displayed only if that parameter is not supplied.

__animal.xml__
```xml
<div>
  <h1 uses="name"/>
  <p>Weight: <span uses="weight"/><span uses="-weight">unknown</span></p>
</div>
```
### Module Comments<a id="module-comments"/>
Text preceding the root element in a module is ignored, and can be used for comments.  A ``<comment>`` (or any other) tag with the "uses" attribute set to "+" is also ignored.  Any tags or text after the root element are ignored.

__commentTest.xml__
```xml
this is a comment
<div id="rootElement"/>
  <p>test</p>
  <comment uses="+">Another comment</comment>
</div>
<span>ignore me.</span>
```
__example-pre.html__
```html
...
<commentTest/>
...
```
__example.html__
```html
...
<div id="rootElement" class="commentTest">
  <p>test</p>
</div>
...
```
#### Parameter Declarations<a id="parameter-declarations"/>
Parameters can be declared in the comment section.  This makes it easier to see what parameters a module takes.

__animal.xml__
```xml
uses: name, url
<span>
  <a uses="name href=url"/>
</span>
```
## Loading Data<a id="loading-data"/>
_Loading data from javascript is described in [Using Modest in Javascript](#using-modest-in-javascript)_.

The methods for loading data into a template are listed below in order of preference.  If data from two methods conflict, the more-preferred method will override the less-preferred method.
* html tags
* the ``data`` attribute
* the ``remotedata`` attribute

### Html tags<a id="html-tags"/>
This is the method used in the [Module Parameters](#module-parameters) examples.
```html
<person>
  <name>Bob</name>
</person>
```
The parameters are supplied by html tags inside the module element.

### The ``data`` attribute<a id="the-data-attribute"/>
The ``data`` attribute gets the parameters from a local file. For example,

__bob.json__
```json
{ 
  "name" : "Bob"
}
```
__example-pre.html__
```html
<person data="bob.json"/>
```
would result in the same output as the [html tags](#html-tags) example above.

### The ``remotedata`` attribute<a id="the-remotedata-attribute"/>
The ``remotedata`` attribute is used for loading data from a remote url.
```html
<person remotedata="http://dataserver/person/bob"/>
```
## Preprocessing Javascript<a id="preprocessing-javascript"/>
Modest can preprocess javascript files.  When the ``modest`` command is run, it looks for ``<script>`` tags that have the ``pre`` attribute.   The javascript will be executed and the script tag will be removed.

__example-pre.html__
```html
<html>
  <head>
    <include>animal</include>
  </head>
  <body>
    <script src="addCow.js" pre></script>
  </body>
</html>
```
__animal.xml__
```xml
uses: name, url
<div>
  <a uses="name href=url"/>
</div>
```
__addCow.js__
```javascript
var cow = {
  "name" : "cow",
  "url" : "http://en.wikipedia.org/wiki/Cattle"
};
$(document.body).append(modest.render('animal',cow));
```
__example.html__
```html
<html>
  <head>
  </head>
  <body>
    <div class="animal">
      <a class="name" href="http://en.wikipedia.org/wiki/Cattle">cow</a>
    </div>
  </body>
</html>
```