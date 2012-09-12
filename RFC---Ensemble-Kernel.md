Ensemble is a system based on Zend Framework 2. With a set of modules it provides a DRY way to create "pages" in a website. A Page in this context is a web address (URI) where, in Zend Framework 2 terms, a route is provided and some navigation configured. Ensemble concentrates around pages with content management involved. For example, static text pages, contact forms, blogs and portfolios are common scenarios for pages. In all examples, content management is required, pages have routing and navigation and modules might be designed DRY to supply multiple pages with content from a single module.

The goal for ensemble is to supply a Content Management Framework: it must be made easy to create content managed application with the option for application developers to create their own, custom Content Management System. Ensemble has the goal to make this setup flexible and powerful, without compromising 3rd party modules which already provide other kind of MVC structure (example: the routing of ZfcUser can reside next to the routing of pages in Ensemble).

# Ensemble's kernel
Ensemble centralizes all features around a kernel. The kernel is an opinionated ZF2 module where a page entity is used to build a site. Multiple pages build the so-called sitemap in a tree structure. This structure is used for both routing and navigation. The kernel uses events to direct the application flow and leverage ZF2 components as much as possible. Two important events are used throughout the application life cycle:

![Flow](http://juriansluiman.nl/caps/c15bae.png)

There are similarities in `bootstrap` vs `dispatch` and `parse` vs `load`: bootstrap is unaware of any specific route, in dispatch the specific controller/action is executed. In parse, all page entities are parsed into a route and navigation structure (unaware of what page later needs to be loaded) and load is specifically meant to trigger when an ensemble page is executed. 

Some example listeners for the parse event:

1. Load all routes (from cache, if present) and inject those into the router
2. Load all navigation pages (from cache, if present) and set the container as default in the view helper

Some example listeners for the load event:

1. Load the page entity from the database
2. Find the page in the navigation tree and mark it active
3. Inject the title of the page into the `headTitle` view helper

# Goal of the kernel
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