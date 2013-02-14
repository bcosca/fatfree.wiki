## Where can I get more help?

* Download the CMS sample https://github.com/bcosca/fatfree/blob/archive/f3-3.0.1.cms.demo.zip
* Looking for more usage examples? Take a look at the [Framework Unit Tests](https://github.com/bcosca/fatfree/tree/dev/app). There you'll find lots of code samples of the built-in features.
* Join us at #fatfree on freenode IRC network. [Use Webchat now!](http://webchat.freenode.net/?channels=fatfree)
* We have an active community in Google Groups [f3-framework](https://groups.google.com/forum/#!forum/f3-framework)
* Post questions in Stack Overflow [fat-free-framework](http://stackoverflow.com/questions/tagged/fat-free-framework) if that's your preference.

## Should I use the static calling convention (F3::xxx) or call an instance of F3 (like $f3->xxx)?

Static method calling convention has been deprecated. It will be dropped in the next major version.

## Should I use the static calling convention (F3::xxx) or call an instance of F3 (like $f3->xxx)?

Static method calling convention has been deprecated. It will be dropped in the next major version.

## Can I run F3 in a sub-directory?

Well, best practice is to run F3 on your own [virtual host](https://github.com/bcosca/fatfree#sample-apache-configuration), so that it's always the root of your domain.
But in some cases, when working on a server, where F3 is not located in the web root, i.e. on shared webhosting services, where you possibly don't have the choice to setup vhosts or for testing purpose, you might need some extra workarounds.

Let's say F3 runs in _mydomain.com/myapp/_. Maybe you think you need to update your .htaccess file now and add a `RewriteBase /myapp`, but as long as the _.htaccess_ file is also located where the index.php is, you don't need to add it, because the server will take the current path as Base by default.

But you will notice some weird behaviours with your pagelinks. 
When you are on _mydomain.com/myapp/page1/_ and click a link like `<a href="page2/">`, it goes to _mydomain.com/myapp/page1/page2/_ instead of the desired _mydomain.com/myapp/page2/_. Well you could add a leading slash to your links like `/page2/`, but then it becomes an absolute link that goes to _mydomain.com/page2/_ and fixing that by adding the app-path to each link in your template, like `href="/myapp/page2/"`, just feels crappy. 

The solution to this is using the [HTML <base> Tag](http://www.w3schools.com/tags/tag_base.asp). Just add it in the head section of your template, like `<base href="myapp/">` (with tailing slash). Your links will now behave correctly. Unfortunately the Internet Explorer browser only supports absolute paths as base href value. But adding `<base href="http://mydomain.com/myapp/">` is not that comfortable, as you might need (switching dev and live server, http / https). So, to get a bit sugar on this, [KOTRET](https://github.com/KOTRET) was so friendly and wrote this little [snippet](http://534f.de/UEjCLcSt/php), that automatically computes the absolute base path. Just put that in a Utils class and add `<base href="{{ Utils::getBaseUrl() }}">` to your template. Now it's fine. The base tag also affects CSS links you might have used in a relative way, like `background-image: url(../img/page_bg.jpg)`. They are also working like expected now.