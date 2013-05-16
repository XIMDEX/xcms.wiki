After a couple weeks working hard, today we can show you the new release of **Ximdex CMS: version 3.4**.

First of all, we have updated some important libraries that Ximdex CMS use:
* **Smarty** libraries, up to 3.1.12 version.
* **jQuery** and **jQuery UI** libraries, up to 1.8.2 and 1.9.1 version respectively.

We have also made ​​changes to the core parts of the code to adapt it to the requirements of PHP 5.4. We have eliminated some warnings that appeared in the logs because of deprecated functions or for new syntax formalities to be adopted.

Another improvement we have added in this new version is **caching actions**. In Ximdex, to see what action a user can run on a particular node of the tree, we check that the associated role allows it. Now, thanks to the enabled caching, this operation is performed only once, thus freeing the server for new requests which in essence are the same every time we opened the same action on the same node.

![Caching actions](http://4.bp.blogspot.com/-cb1XShjWDMg/UZCXzkpaOxI/AAAAAAAAAC4/NS3671tjxb0/s320/caching.png)

We also developed a new **image gallery** where you can preview in a glance all the images stored in one folder.

You can browse and preview each of the images individually by clicking on each of them. A info box will be displayed as you can see in the following image:

![Image Gallery](http://3.bp.blogspot.com/-UBGJ4a3abHI/UZCRs4rRLjI/AAAAAAAAACc/c4wM_15WR90/s400/picasso_gallery.png)