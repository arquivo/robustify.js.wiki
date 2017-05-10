To robustify an web page the following code snippet has to be inserted at the bottom of the body element of the web page:

    <body>
        ...
        ...
        <!-- Code to redirect broken links to web-archived versions-->
        <script src="http://robustify.arquivo.pt/robustifyArquivoPT.js"></script>
        <script>
            robustify({});
        </script>
        <!-- End -->
    </body>