Ensemble centralizes all features around the kernel. The kernel is an opinionated ZF2 module where a page entity is used to build a site. Multiple pages build the so-called sitemap in a tree structure. This structure is used for both routing and navigation. The kernel uses events to direct the application flow and leverage ZF2 components as much as possible. Two important events are used throughout the application life cycle:

![Flow](http://juriansluiman.nl/caps/c15bae.png)

# Goal of this module
The kernel must address the connection between a "Page" and a "Module". The page is an ensemble entity whereas the module is a ZF2 module providing content for this page. As an example in this RFC, a "MyText" module will be used where a page-specific text is loaded from the database and showed when this module is dispatched.

Furthermore the kernel helps to reuse common site features as page titles, navigation structures and route assemblies.

# The link between a page and a module
A page is attached to a single module. One module can provide content for multiple pages. A page is aware of its module because of the module identifier. In above example, the MyText module will use an identifier "text", for example. A part of the interface of a page:

```php
<?php

interface PageInterface
{
  // more methods here

  public function getModule();
  public function getModuleId();
}
```

In above example, the page connected to the MyText module, will output `text` when `$page->getModule()` is called. Because the module must be aware of a specific identifier, the `PageInterface::getModuleId()` is introduced. When for example an "About me" page is connected to the MyText module, the MyText module will display a text with id 23. When `$page->getModuleId()` is called, it will return `23`.

# The Parse event

# The Load event