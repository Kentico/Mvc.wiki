The Mvc repository contains a sample web application [Dancing Goat](../tree/master/src/DancingGoat) that demonstrates features related to [MVC development](https://docs.kentico.com/k11/developing-websites/developing-sites-using-asp-net-mvc/developing-mvc-applications) support. 

The MVC demo site, [Dancing Goat](../tree/master/src/DancingGoat), is built to showcase the usage of Kentico features when developing your MVC applications. Below you can find the reasoning behind some of the decisions made when building the Dancing Goat demo site.

## Contents
1. [Architecture](#architecture)
1. [Data storage](#data-storage)
1. [Repositories](#repositories)
1. [Dependency injection](#dependency-injection)

## Architecture
The ASP.NET MVC development model in Kentico is based on a completely different approach when compared to developing websites using the [Portal engine](https://docs.kentico.com/k11/developing-websites/developing-websites-using-the-portal-engine). The ASP.NET MVC application runs separately from Kentico and represents the presentation layer of your site. Kentico application represents the administration interface for content. Both applications connect to the same SQL database and use Kentico API calls when asking for data from the database.

### Why is the MVC application separated?
The two applications run separately (ideally assigned different Application Pools in IIS). This means that the MVC application doesn't interfere with the Kentico application. In addition, the release cycle for Kentico MVC NuGet packages is independent of Kentico CMS.

The primary reason for the separation was to make the MVC development easier for the developer. MVC developers don't need to be familiar with the process of building websites in Kentico CMS. They can continue to develop the ASP.NET MVC site the way they are used to. This includes using all their favorite tools and libraries.

### Why are Kentico libraries in the MVC project?
In order to make API calls to Kentico database, the MVC project has to reference the Kentico CMS libraries. The main _Kentico.Web.Mvc_ NuGet package provides references to Kentico API which allows manipulation with the site's data. The other required NuGet package, _Kentico.Libraries_, contains the majority of the libraries used by the Kentico application itself.

Since the _Kentico.Libraries_ package is meant for a variety external applications, some of the provided libraries may not be supported for MVC development. See [Supported and unsupported Kentico features on MVC sites](https://docs.kentico.com/k11/developing-websites/developing-sites-using-asp-net-mvc/supported-and-unsupported-kentico-features-on-mvc-sites) page for more details.

### How are the two applications synchronized?
Content synchronization (including the [smart search](https://docs.kentico.com/k11/configuring-kentico/setting-up-search-on-your-website/using-locally-stored-search-indexes) indexes) between the two applications is handled by the **Web farm** functionality in Kentico. Each application represents a web farm server. We recommend using the _Automatic_ Web farm mode. For more information about setting up web farm servers, see the [Configuring web farm servers](https://docs.kentico.com/k11/configuring-kentico/optimizing-website-performance/setting-up-web-farms/configuring-web-farm-servers#Configuringwebfarmservers-Configuringwebfarmsautomatically) page in the Kentico documentation.

### How are page URL patterns defined?
Content only pages in Kentico give content editors control over a part of a page URL called _page alias_ (also known as SLUG). This part of a URL identifies a page using human-readable keywords. Page alias should not be used as the only page identifier when displaying a page. The recommended practice for identifying pages that use page aliases is to use URLs that consist of **NodeID** (the main identificator) and **Page alias** (the SLUG). This is mainly to ensure SEO in case the page alias of a page changes. Internally, _page alias_ is the _NodeAlias_ of the content only page.

You can find more details in the Kentico documentation on the [Providing friendly URLs on MVC sites](https://docs.kentico.com/k11/developing-websites/developing-sites-using-asp-net-mvc/developing-mvc-applications/providing-friendly-urls-on-mvc-sites) page. This includes information such identifying and retrieving pages based on a page alias.

### Why are CSS files stored within the MVC project and not in Kentico?
CSS files are stored on the filesystem within the MVC project to make the development easier. This way you can use your favorite tools (such as [LESS](https://en.wikipedia.org/wiki/Less_%28stylesheet_language%29), [SASS](https://en.wikipedia.org/wiki/Sass_%28stylesheet_language%29), [grunt](http://gruntjs.com/) and so on) to manipulate with CSS files. You can also utilize the Microsoft web optimization package to bundle CSS files together and serve only one bigger CSS file. See [Bundling and Minification](http://www.asp.net/mvc/overview/performance/bundling-and-minification) on [asp.net](http://asp.net) for more information.

## Data storage
In Kentico, you can store data in [Pages](https://docs.kentico.com/k11/managing-website-content/working-with-pages), [custom module classes](https://docs.kentico.com/k11/custom-development/creating-custom-modules#Creatingcustommodules-Addingclassestomodules), [custom tables](https://docs.kentico.com/k11/developing-websites/defining-website-content-structure/custom-tables), or [media libraries](https://docs.kentico.com/k11/managing-website-content/working-with-files/media-library-files). Each comes with its own use case and offers a different set of features. 

### Where is data stored?
The Dancing Goat demo site stores data in **Pages** because it offers the following features:

* You can display pages in [Preview mode](https://docs.kentico.com/k11/developing-websites/developing-sites-using-asp-net-mvc/developing-mvc-applications/adding-preview-mode-support-for-mvc-sites) in the Pages application without going directly to the live site.
* You can use [page field attachments](https://docs.kentico.com/k11/managing-website-content/configuring-the-environment-for-content-editors/creating-grouped-page-attachments).
* You can add new [language versions of pages](https://docs.kentico.com/k11/multilingual-websites/editing-the-content-of-multilingual-websites).
* You can define life cycle of pages with [Workflows](https://docs.kentico.com/k11/managing-website-content/working-with-pages/using-workflows).
* You can set [Related pages](https://docs.kentico.com/k11/developing-websites/loading-and-displaying-data-on-websites/displaying-data-advanced-scenarios/displaying-related-pages-using-named-relationships).

All of these features are available out-of-the-box with Pages.

### How is the content structured?
Content tree structure defined in the Pages application doesn't correspond with site structure you see on the live site. Data in the content tree is saved in flat structure. The Dancing Goat demo site works with pages based on their individual _page types_ instead of explicitly specifying their _path_. Such design leads to better performance because matching a page type is less expensive than matching a page path ( `=` vs `LIKE '/path/%'`).

### How are attachments stored?
Since the data storage is managed by Pages, attachments are stored in page type fields. The Kentico API for field attachments has been improved and is strongly typed. Page attachments can be displayed in a _View_ by using the following code:

`<img src="@Url.Kentico().Attachment(Model.Fields.Teaser)" />`

## Repositories
The Dancing Goat demo site contains the [Repositories](../tree/master/src/DancingGoat/Repositories) folder, which consists of repository interfaces (e.g. _IAboutUsRepository.cs_) and their implementations (e.g. _KenticoAboutUsRepository.cs_). This repository pattern helps create a level of abstraction for the data the MVC application works with. Its purpose is to reduce the complexity and expose only a limited set of methods required in the demo site. With such design, the demo site can communicate with the Kentico database by using a simple interface.

### What are the advantages of the repository pattern?
* It provides a concrete data interface for the MVC application.
* Writing unit tests for controllers is much easier. You are able to swap the default repository implementation with a fake repository implementation, which does not communicate with a database.
* You can use automated data caching for all repositories with the cooperation of the DI container (see [Dependency Injection](#dependency-injection) below) using its _InterfaceInterceptors_ feature.

## Dependency injection
During the creation of the Dancing Goat demo site, there were two main criteria for the MVC application. It needed to be **decoupled** and **easily testable**. This means that the MVC application has to consist of components that are autonomous and unaware of one another, which in turn makes them easier to unit test. The [dependency injection](http://martinfowler.com/articles/injection.html) (DI) design pattern, as an implementation of the Inversion of Control (IoC) pattern, is used in the MVC application in order to meet the requirements.

### Which DI container is used?
The MVC application uses the [Autofac DI/IoC container](https://github.com/autofac/Autofac) for Microsoft .NET. Following are some of the reasons for its choice:
* It has a clean and simple core that can be easily extended.
* It contains a sufficient set of features for the purpose of the demo.
* It did well in performance tests.

![Analytics](https://kentico-ga-beacon.azurewebsites.net/api/UA-69014260-4/Kentico/Mvc/wiki/How-Dancing-Goat-web-application-works?pixel)