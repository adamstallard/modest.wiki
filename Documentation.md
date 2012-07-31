##Previewing Modest Code

You can generate a preview of the modest html code you are working on by including ``<script>modest-preview.js</script>`` in your html head, like this:

    <html xmlns="http://www.w3.org/1999/xhtml">
     <head>
      <link rel="stylesheet" type="text/css" href="http://yui.yahooapis.com/3.5.1/build/cssreset/cssreset-min.css"/>
      <link rel="stylesheet" type="text/css" href="main.css"/>
      <script src="http://ajax.googleapis.com/ajax/libs/jquery/1/jquery.min.js"></script>
      <script src="modest-preview.js"></script>
      <include path="modules" js="true">searchresult</include>
    </head>
    ...