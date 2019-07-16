# robustify.arquivo.pt

**This project was abandoned because the robustify client-side script caused problems with the replay of web-archived pages that included it.**

Details: For instance, [this page included the robustify script when it was on the live-web](https://arquivo.pt/wayback/20180628131252/http://visibilidade.net/tutorial/index.html). The navigation among links to content that is web-archived it works fine, for example among internal links ([Cor do texto: baixo contraste é suicídio](https://arquivo.pt/wayback/20180628131252/http://visibilidade.net/tutorial/Cor-do-texto-baixo-contraste.html)). The robustify.arquivo.pt/statuscodeArquivoPT.php returns 200 and the wayback link (/wayback/20180628131252/http://visibilidade.net/tutorial/Cor-do-texto-baixo-contraste.html) is kept enabling the users to continue their navigation across web-archived pages.

However, if the links reference a web-archived version of a resource that was not web-archived, the robustify.arquivo.pt/statuscodeArquivoPT.php returns 404 and the robustify script is applied that redirects links to the web-archived links using the wayback URL as parameter https://www.arquivo.pt/wayback/20180628131252/http://robustify.arquivo.pt/statuscodeArquivoPT.php?url=http%3A%2F%2Fvisibilidadenet.wordpress.com%2F2012%2F12%2F28%2Fa-escrita-para-a-web-obedece-a-regras-diferentes.

Observe this behavior by navigating through the page link [A escrita para a web obedece a regras diferentes:](https://arquivo.pt/wayback/20180628131252/http://visibilidadenet.wordpress.com/2012/12/28/a-escrita-para-a-web-obedece-a-regras-diferentes/) but ensure first that the site [http://visibilidadenet.wordpress.com](http://visibilidadenet.wordpress.com) is still online.

Robustify.arquivo.pt is a mechanism that automatically fixes broken links in web pages. 

When a broken link is detected, it provides users the option to access a previous version of the linked web page that was preserved by a web archive. Webmasters just need to add one single line of code to benefit from this feature on their sites and stop worrying about fixing the numerous broken links that rise across their old pages.

robustify.js is a javascript that attempts to fight [link rot](https://en.wikipedia.org/wiki/Link_rot) or content drift with an implementation of Herbert Van de Sompel's [Memento Robust Links - Link Decoration](http://robustlinks.mementoweb.org/spec/) specification, in context of the [Hiberlink](http://hiberlink.org/) project.

robustify.js will make any clicked hyperlink test if the linked page is available online. If it is not, it will redirect the user to a web archive, by default using the [Memento Time Travel service](http://timetravel.mementoweb.org/).

This repository is a fork from [René Voorburg robustify.js](https://github.com/renevoorburg/robustify.js). It provides a customized version named [robustifyArquivoPT.js](https://github.com/arquivo/robustify.js/blob/master/js/robustifyArquivoPT.js) that use the [Arquivo.pt Robustify Service](http://robustify.arquivo.pt) to verify the status code of a URL and retrieving an archived version of the URL from the Arquivo.pt infrastructure.

Websites using the robustify.js with [Arquivo.pt](http://arquivo.pt) infrastrutucture:
- http://sobre.arquivo.pt
- http://visibilidade.net
- http://semplanos.com
- http://cascaisgarage.pt


## How to use ?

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


## How _robustify.arquivo.pt_ works ?


![Robustify diagram](https://github.com/arquivo/robustify.js/blob/master/robustifyDiagram.png)

**1. Embedded script**

   * The workflow starts by integrating the following script into the HTML page.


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

**2. Trigger the onclick event**

When the HTML page is loaded by the browser an onclick event is added to all the anchors (href attribute). At each click on a link is called the robustLink function of the service robustifyArquivoPT.js.

**3. Process anchor** 

Process the link, tests if given link is available by calling a JSON service, robustify.arquivo.pt/statuscodeArquivoPT.php, resulting object is presented to callback. 

**4.Call the service** 

Calls the service **statuscodeArquivoPT.php** with the following parameters:

  * **link**: the url to be tested
  * **uA**: the user agent of the client page
  * **origin**: current page location

**5. Process URL** and **6. Request to link** 

The JSON service, implemented in PHP, starts by making a GET request to the link being tested. To do this, it builds the request headers based on the information provided, such as the user agent and reference. After sending the request and obtaining the response, extract the status code from the header of the response. Analyzes the status code, if status code is 403 or 405 repeats the request, changing the order type to HEAD. Otherwise, it analyzes the location field of the response header, if it’s not empty (redirect), it follows the next link up to a depth of 5 levels. Finally, it returns the status codes of all attempts to access the various links.

If the service receives as a GET parameter, the value soft404detect indicates that we want to parse the 404 soft. For this, the script generates a random link path that returns 404, and generates a hash with that page. It then generates hash of the final page found in the previous step, if they are the same the script assumes that it is soft 404. It should be noted that to enable being functionality has to be sent the Get soft404detect parameter.

**7. Redirect** 

After receiving the response from the service, it is analyzed whether the status code of the response is a 200. If so, a new url is constructed to which the page will be redirected based on the configured settings, which in our case are:

`"archive"        : "http://arquivo.pt/wayback/{yyyymmddhhmmss}/{url}"`

Where yyyymmddhhmmss will be replaced by the current* date and url by the url tested. Before being redirected a popup with the text that is configured in the settings is shown:

`"offlineToVersionurl" : "Página não encontrada  será redirecionado para uma cópia preservada pelo Arquivo.pt."`

If the answer is a 200, be redirected to the url tested.

*If the anchor tag contains the data-versiondate attribute, this value will be assumed. Otherwise, the current date is considered.

### Example of request to statuscodeArquivoPT.php

[http://robustify.arquivo.pt/statuscodeArquivoPT.php?url=http://www.publico.pt&origin=http://www.google.pt&uA:Mozilla/5.0%20(Windows%20NT%206.1;%20Win64;%20x64;%20rv:47.0)%20Gecko/20100101%20Firefox/47.0](http://robustify.arquivo.pt/statuscodeArquivoPT.php?url=http://www.publico.pt&origin=http://www.google.pt&uA:Mozilla/5.0%20(Windows%20NT%206.1;%20Win64;%20x64;%20rv:47.0)%20Gecko/20100101%20Firefox/47.0)

### Response elements

`{"request":"http:\/\/www.publico.pt","headers":[{"statuscode":200}]}`

