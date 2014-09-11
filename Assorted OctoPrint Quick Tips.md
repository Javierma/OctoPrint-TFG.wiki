[//]: # (This is a comment that will not be included in the HTML output)
[//]: # (If you add another Quick Tip please don't forget to add a link to it in the index)
[//]: # (Try to keep the quick tips short)

Please add any quick tips for Octoprint that you can think of in this Wiki page!

***

## Index

[Shellinabox - SSH using your browser](https://github.com/foosel/OctoPrint/wiki/Assorted-OctoPrint-Quick-Tips#shellinabox---ssh-using-your-browser)

***

### Shellinabox - SSH using your browser

On the Raspberry Pi or whatever machine you are using to host OctoPrint:

`apt-get install shellinabox` (or equivalent command in your Linux dsitribution)

and open a tab on your browser pointing to _theaddressofyourOctoPrintserver_:4200

The first time you'll get a warning about a self-signed certificate.

Now you have SSL-encrypted access to a shell on your OctoPrint server using a Web browser.