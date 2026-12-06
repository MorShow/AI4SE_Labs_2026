# Question 3 answers

Customizing the console stylesheet

## Basic

Source [answers_1.json](answers_1.json)

The DRAGONRIDER console serves its own HTML and CSS from the dependency JAR. For the older HeraldServlet, the page requests the bundled stylesheet through the rsc=css parameter. Add a servlet filter mapped to /dragon-rider-console, let the dependency write its CSS, and append application-specific rules afterward so they take precedence. Example overrides are to place overflow-x:auto on .widget-table .widget-content, restore display:table on .widget-table .table, and allow table cells to wrap long content. The dependency JAR can be inspected in IntelliJ under Maven Dependencies, but editing the copy in the Maven repository is temporary. For the newer DragonRiderServlet, the styles are separate static CSS resources. The customCSS parameter is present in this repository, but its value is only stored and is not referenced by the Thymeleaf templates.

## Rude

Source [answers_2.json](answers_2.json)

For the embedded HeraldServlet, DRAGONRIDER serves its bundled stylesheet from the same servlet through the rsc=css parameter. Keep the dependency JAR unchanged. Add an application-owned CSS override and use a Spring OncePerRequestFilter with ContentCachingResponseWrapper to append the rules to the CSS response. In the current source, useful selectors include .table, .widget-table, and .widget. For the newer DragonRiderServlet, the customCSS parameter is stored, but the checked-out Thymeleaf templates do not reference it, so setting that parameter alone does not load an override stylesheet.

## AGENTS.md

Source [answers_3.json](answers_3.json)

DragonRider has two console implementations, and each loads CSS differently.

### Template-based console

The stylesheet is:

[style.css](C:/Users/aleks/OneDrive/Desktop/Studying/University/Masters/software_ai/cvicenia/AI4SE_Labs_2026/Week_09_LargeRepository/reserve/dragon-rider/dragon-rider-web/src/main/resources/static/css/style.css)

The table rule currently contains:

```css
.table {
    display: block;
    overflow-x: auto;
    overflow-y: hidden;
}
```

The template loads it from:

[view-header.html](C:/Users/aleks/OneDrive/Desktop/Studying/University/Masters/software_ai/cvicenia/AI4SE_Labs_2026/Week_09_LargeRepository/reserve/dragon-rider/dragon-rider-web/src/main/resources/views/view-header.html:24)

In IntelliJ, open **External Libraries**, locate the `dragon-rider-web` Maven dependency, and inspect its JAR contents.

For a reproducible change, copy the complete stylesheet into your application at:

```text
src/main/resources/static/css/style.css
```

Then append an override such as:

```css
.widget-content {
    overflow-x: auto;
}

.widget-content table.table {
    display: table;
    width: 100%;
    overflow: visible;
}
```

Inspect the browser’s **Computed** and **Styles** panels to identify the selector that clips the table. Avoid editing the JAR inside `.m2`, since Maven can replace it.

The servlet parameter named `customCSS` does not automatically add a stylesheet in this repository version. Loading a custom stylesheet after the DragonRider stylesheet requires overriding the template or changing the web module.

### Embedded `HeraldServlet`

The embedded console uses:

```text
/rsc=css
```

It loads the embedded resource `dragonrider-embedded-css.dat` through [ConsoleRenderer.java](C:/Users/aleks/OneDrive/Desktop/Studying/University/Masters/software_ai/cvicenia/AI4SE_Labs_2026/Week_09_LargeRepository/reserve/dragon-rider/dragon-rider-web/src/main/java/org/dragonrider/web/embedded/ConsoleRenderer.java:586).

For this servlet, modify or replace the embedded CSS resource, or change the embedded HTML template to load your own stylesheet after the built-in one. Editing `static/css/style.css` affects the template-based console only.

## AGENTS.md + grep

Source [answers_4.json](answers_4.json)

DragonRider has two web-console implementations. If the application uses the embedded HeraldServlet, the page loads its bundled stylesheet through the request parameter ?rsc=css. ConsoleRenderer loads the classpath resource dragonrider-embedded.css, and its CSS loader is private static. The dependency therefore does not expose the stylesheet as a Spring bean or provide a direct injection method.

Do not edit the file under IntelliJ External Libraries because Maven will replace it. Put an application-owned override file in the application, for example src/main/webapp/css/dragonrider-overrides.css, and inject it with a servlet filter. The filter can intercept the HeraldServlet resource request where rsc=css, append the override CSS to the bundled response, and then return the combined CSS.

Useful rules for a narrow table are:

```css
.widget-content {
    overflow-x: auto;
}

#featureTable,
#propertyTable,
#auditTable {
    display: table;
    width: 100%;
    table-layout: fixed;
}

#featureTable th,
#featureTable td,
#propertyTable th,
#propertyTable td,
#auditTable th,
#auditTable td {
    white-space: normal;
    overflow-wrap: anywhere;
    word-break: break-word;
}
```

The embedded feature, property, and audit tables use the IDs featureTable, propertyTable, and auditTable. The bundled style.css currently makes .table a block with horizontal overflow, so moving overflow to the containing widget and restoring table layout avoids clipping in many cases.

If using DragonRiderDispatcherServlet, the views link to packaged files such as static/css/style.css and static/css/bootstrap-responsive.min.css. Override those styles through an application template or a response filter. The current source declares a customCSS servlet parameter, but the packaged templates do not consume the corresponding URL_CSS variable, so that parameter is not a reliable extension point in this version.

For a permanent change to the markup or bundled stylesheet, fork the dragon-rider-web module and publish an internal Maven version. Use IntelliJ to inspect the dependency source, but keep the actual customization in the application or in that maintained fork.
