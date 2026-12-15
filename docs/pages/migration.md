# Migration

<p class="uk-text-lead">Migrate an existing UIkit website to the latest version.</p>

***

## Migration from UIkit 3.25 to 3.26

UIkit 3.26 renames Floating Shadow from `.uk-box-shadow-bottom` to `.uk-floating-shadow`. Just find and replace the old class in your markup and custom CSS. Logo, Dropcap, Floating Shadow and Overflow are now documented as standalone components instead of being grouped under the Utility component.

Stacked grid columns now use `row-gap` without relying on the `uk-grid` attribute. If you added `uk-grid` only to create vertical spacing in a stacked layout, you can remove it. Keep it when you rely on grid JavaScript features such as masonry, parallax or dividers.

Additionally, Margin and Padding utilities no longer rely on `!important`. To support this, selector specificity was reduced in the Grid, Base and Form components. Direction-specific Margin utilities also take precedence over general ones. If your custom CSS or UIkit build relies on the previous specificity or override behavior, review those rules.

The [Overflow component](overflow.md) no longer uses the `uk-overflow-fade` attribute. Replace it with the `uk-overflow-drag` attribute and add the `.uk-overflow-fade-x` or `.uk-overflow-fade-y` class together with the `.uk-overflow-fade-animate` class. Also add the `.uk-min-width-max-content` class to the child element. If you use the `@overflow-fade-size` Less variable, replace it with the `--uk-overflow-fade-size` CSS variable.

```html
<div class="uk-overflow-fade-x uk-overflow-fade-animate" uk-overflow-drag>
    <ul class="uk-subnav uk-min-width-max-content">…</ul>
</div>
```

The Overflow component also no longer supports the `uk-overflow-auto` attribute, including its `sel-container` and `sel-content` options. The `.uk-overflow-auto` class still works. To make an overflow container fill the remaining height of a parent container, add the `.uk-flex-expand-height-start` class to the parent and replace the attribute with the `.uk-flex-expand-height-end` and `.uk-overflow-auto` classes. Learn more in the [Flex component](flex.md#expand-height). For a scrollable modal body, also add the `.uk-max-height-1-1` class to the modal dialog. See the [Modal component](modal.md#overflow) for a full example.

```html
<div class="uk-modal-dialog uk-flex-expand-height-start uk-max-height-1-1">
    <div class="uk-modal-header">…</div>
    <div class="uk-modal-body uk-flex-expand-height-end uk-overflow-auto">…</div>
</div>
```

The [Slider component](slider.md) no longer supports `.uk-slider-container-offset` or the `@slider-container-offset-*` Less variables. Wrap the slider container in an element with the `.uk-overflow-offset-y` class instead.

The [Accordion component](accordion.md) now uses a heading element containing an anchor for each accordion title. Update your markup by moving the `.uk-accordion-title` class from the anchor to the heading and keeping the accordion icon inside the anchor. Choose the heading level to fit your page structure. Clicks on the heading outside the anchor no longer toggle the item. For example:

```html
<h3 class="uk-accordion-title">
    <a href>Item 1 <span uk-accordion-icon></span></a>
</h3>
```

The [Height component](height.md#usage) renames its maximum height utility classes. Replace the following classes in your markup and custom CSS.

| Class                   | Replace with            |
| ----------------------- | ----------------------- |
| `.uk-height-max-small`  | `.uk-max-height-small`  |
| `.uk-height-max-medium` | `.uk-max-height-medium` |
| `.uk-height-max-large`  | `.uk-max-height-large`  |

The [Parallax component](parallax.md) and the parallax options of the [Grid component](grid.md#parallax) now use scroll-driven animations. Browsers without scroll timeline support show the content without the parallax effect.

Finally, UIkit 3.26 removes the `Dimensions`, `empty()`, `fastdom`, `hasTouch`, `isVoidElement()`, `last()`, `MouseTracker`, `mute()`, `pause()`, `play()`, `positionAt()`, `ready()`, `sortBy()` and `toEventTargets()` JavaScript utilities. Use `coverDimensions()` instead of `Dimensions.cover()`. The `Transition` utility no longer triggers the `transitionend` and `transitioncanceled` events. If you use them in custom JavaScript, update your code to no longer rely on them.

***

## Migration from UIkit 3.24 to 3.25

UIkit 3.25 refactors the [Accordion component](accordion.md). The accordion style got moved in a dedicated style modifier to allow the accordion being used without any style. To apply the default style update your markup by adding the `.uk-accordion-default` class to all accordions. We renamed the all accordion Less variables and hooks accordingly. Just find and replace these Less variables and hooks if you are using them in a custom Less theme.

| Less variable          | Replace with                   |
| ---------------------- | ------------------------------ |
| `@accordion-*`         | `@accordion-default-*`         |
| `@inverse-accordion-*` | `@inverse-accordion-default-*` |

| Less hooks                  | Replace with                        |
| --------------------------- | ----------------------------------- |
| `.hook-accordion-*`         | `.hook-accordion-default-*`         |
| `.hook-inverse-accordion-*` | `.hook-inverse-accordion-default-*` |

Additionally, the accordion icon is now generated by a JavaScript component rather than being compiled into the CSS. To restore the icon, simply add a `span` element with the `uk-accordion-icon` attribute at the end of the accordion title. For example:

```
<a class="uk-accordion-title" href>Item 1 <span uk-accordion-icon></span></a>
```

### Less Variables

The following Less variables are also renamed. Just find and replace these Less variables if you are using a custom Less theme.

| Less variable            | Replace with                          |
| ------------------------ | ------------------------------------- |
| `@form-padding-vertical` | `@form-multi-line-padding-vertical`   |

***

## Migration from UIkit 3.23 to 3.24

UIkit 3.24 refactors the [Countdown component](countdown.md). Almost all Less variables are removed. If you have customized the countdown using Less variables, you have to remove them. Simply search for `@countdown` in your Less files. Instead use text classes from the [Heading component](heading.md) or [Base component](base.md) to style the countdown.

We also deprecated the `automute` option in Video and Cover component. Use `muted` attribute for videos, `mute=1` for YouTube and `muted=1` for Vimeo instead.

We removed the `@deprecated` Less variable. If you have set the variable to `true` in your custom UIkit theme, simply remove it and make sure you have applied the migration from [UIkit 3.0 to 3.1](#migration-from-uikit-30-to-31) and [UIkit 3.4 to 3.5](#migration-from-uikit-34-to-35)

***

## Migration from UIkit 3.22 to 3.23

UIkit 3.23 renames the `minHeight` option to `min` in the [Height Viewport component](height.md#viewport-height).

| Option      | Replace with |
| ----------- | ------------ |
| `minHeight` | `min`        |

***

## Migration from UIkit 3.21 to 3.22

The [Lightbox component](lightbox.md) got reworked. We removed the `uk-lightbox-toolbar-icon` and `uk-lightbox-button` classes including all their Less variables starting with `@lightbox-toolbar-icon-*` and `@lightbox-button-*`. If you have customized the lightbox using one of these classes or Less variables, you have to remove it.

We renamed the `uk-lightbox-toolbar` class to `uk-lightbox-caption` including all their Less variable. Just find and replace these Less variables if you are using a custom Less theme.

| Less variable                          | Replace with                           |
| -------------------------------------- | -------------------------------------- |
| `@lightbox-toolbar-padding-vertical`   | `@lightbox-caption-padding-vertical`   |
| `@lightbox-toolbar-padding-horizontal` | `@lightbox-caption-padding-horizontal` |
| `@lightbox-toolbar-background`         | `@lightbox-caption-background`         |
| `@lightbox-toolbar-color`              | `@lightbox-caption-color`              |

The following Less variables are also renamed.

| Less variable          | Replace with      |
| ---------------------- | ----------------- |
| `@lightbox-item-color` | `@lightbox-color` |

The [Search component](search.md) now calculates the search box and search icon padding differently. Also, the search medium and large styles are changed to look the same as the search default style but in a different size. If you have customized the Less variables of the search, you need to revise your customizations.

***

## Migration from UIkit 3.20 to 3.21

UIkit 3.21 introduces a search modifier in the [Search component](search.md) which is dedicated for a search used in the navbar. There was an old search modifier with the same name, but it was rather used in dropdowns. We renamed this modifier to medium, since it has a slightly larger style than the default search. Update your markup by replacing the following classes.

| Class              | Replace with       |
| ------------------ | ------------------ |
| `uk-search-navbar` | `uk-search-medium` |

If you have customized the Less variables of the search navbar modifier in a custom UIkit theme, you have to replace them.

| Less variable              | Replace with               |
| -------------------------- | -------------------------- |
| `@search-navbar-*`         | `@search-medium-*`         |
| `@inverse-search-navbar-*` | `@inverse-search-medium-*` |

***

## Migration from UIkit 3.17 to 3.18

If you have created a custom UIkit style and overridden a `*-color-mode` variable, make sure it is set to either `light` or `dark`. It can no longer be set to `none` or be empty.

UIkit 3.18 introduces new `*-color-mode` Less variables for the default and muted style modifiers in Section, Tile, Card and Overlay components, just like for the primary and secondary style modifiers. Since the default UIkit style has light backgrounds, their color mode variables are set to dark by default. If you have a dark custom UIkit style where the color mode variables change to the opposite color, you also have to change the new color mode variables to light.

```
// For dark UIkit styles only

@card-default-color-mode: light;

@overlay-default-color-mode: light;

@section-default-color-mode: light;
@section-muted-color-mode: light;

@tile-default-color-mode: light;
@tile-muted-color-mode: light;
```

***

## Migration from UIkit 3.16 to 3.17

The [Scroll component](scroll.md) now automatically adds the height of a sticky element, for example the sticky navbar, as offset to the scroll target so it is not covered by the sticky element. If there is already an offset for a sticky element, the `offset` option is added up. This means that you don't have to set the offset option to prevent the navbar from covering the scroll target anymore.

The [Grid component](grid.md) now has a new masonry `pack` mode which will sort items into columns with the most room. To keep backward compatibility, setting masonry to `true`, will just use the new `pack` mode. To show items in their natural order, as before, use the `next` mode.

***

## Migration from UIkit 3.15 to 3.16

UIkit 3.16 simplifies some classes in the [Drop component](drop.md). Update your markup by replacing the following classes.

| Class                      | Replace with    |
| -------------------------- | --------------- |
| `uk-dropdown-close`        | `uk-drop-close` |
| `uk-dropdown-grid`         | `uk-drop-grid`  |
| `uk-navbar-dropdown-close` | `uk-drop-close` |
| `uk-navbar-dropdown-grid`  | `uk-drop-grid`  |

The Dropdown, Dropbar and Navbar Dropdown CSS is now based on the Drop component. Therefore, they have no longer individual `z-index` Less variables. If you have used one of those variables in a custom UIkit theme, you have to replace them.

| Less variable              | Replace with    |
| -------------------------- | --------------- |
| `@dropdown-z-index`        | `@drop-z-index` |
| `@dropbar-z-index`         | `@drop-z-index` |
| `@navbar-dropdown-z-index` | `@drop-z-index` |

***

## Migration from UIkit 3.14 to 3.15

The [Nav component](nav.md) in UIkit 3.15 now uses a JavaScript component to create the parent icon for a nav item instead of compiling the parent icon into the CSS. Just search for the `.uk-nav-parent-icon` class and remove it from the markup. Simply use a `span` with the `uk-nav-parent-icon` attribute for each nav item with children instead. Here is a quick example.

```
<ul class="uk-nav-default" uk-nav>
    <li class="uk-parent">
        <a href="#">Parent <span uk-nav-parent-icon></span></a>
        <ul class="uk-nav-sub">…</ul>
    </li>
</ul>
```

### Drop, Dropdown and Navbar Dropdown

The [Drop component](drop.md), [Dropdown component](dropdown.md) and [Navbar component](navbar.md) components remove alignment `*-justify` from the `pos` option. Search for `pos: top-justify`, `pos: bottom-justify`, `pos: left-justify` and `pos: right-justify` and use the new  `stretch` option instead.

| Option                | Replace with                   |
| --------------------- | ------------------------------ |
| `pos: top-justify`    | `pos: top-left; stretch: x`    |
| `pos: bottom-justify` | `pos: bottom-left; stretch: x` |
| `pos: left-justify`   | `pos: left-top; stretch: y`    |
| `pos: right-justify`  | `pos: right-top; stretch: y`   |

The `boundary-align` option is also removed. Search for `boundary: SELECTOR` in combination with `boundary-align: true` and use the new `target` option with the same selector from `boundary` instead.

| Option                                     | Replace with       |
| ------------------------------------------ | ------------------ |
| `boundary: SELECTOR; boundary-align: true` | `target: SELECTOR` |

The `flip` option is split into two options `flip` and `shift`. Update the options as follows.

| Option        | Replace with                |
| ------------- | --------------------------- |
| `flip: false` | `flip: false; shift: false` |

If the Position is `top-*` or `bottom-*`:

| Option    | Replace with   |
| --------- | -------------- |
| `flip: x` | `flip: false`  |
| `flip: y` | `shift: false` |

If the Position is `left-*` or `right-*`:

| Option    | Replace with   |
| --------- | -------------- |
| `flip: x` | `shift: false` |
| `flip: y` | `flip: false`  |

The `display` option is removed. Use `auto-update` instead.

| Option             | Replace with         |
| ------------------ | -------------------- |
| `display: static`  | `auto-update: false` |
| `display: dynamic` | `auto-update: true`  |

### Navbar Dropbar

We removed the style from the dropbar in the Navbar component and now use the new Dropbar component instead. This is why the Navbar component sets `.uk-dropbar` and `.uk-dropbar-top` in addition to the `.uk-navbar-dropbar` class. If you place the dropbar markup manually, you need to add those classes yourself.

In Less we have removed the `@navbar-dropbar-background` variable, so to set a background, use the `@dropbar-background` variable instead. Make sure to add any further style you applied to the navbar dropbar as well.

### Less Variables

The following Less variables are also renamed. Just find and replace these Less variables if you are using a custom Less theme.

| Less variable                            | Replace with                              |
| ---------------------------------------- | ----------------------------------------- |
| `@offcanvas-bar-width-m`                 | `@offcanvas-bar-width-s`                  |
| `@offcanvas-bar-padding-vertical-m`      | `@offcanvas-bar-padding-vertical-s`       |
| `@offcanvas-bar-padding-horizontal-m`    | `@offcanvas-bar-padding-horizontal-s`     |
| `@nav-primary-item-font-size`            | `@nav-primary-font-size`                  |
| `@nav-primary-item-line-height`          | `@nav-primary-line-height`                |
| `@navbar-dropdown-dropbar-margin-top`    | `@navbar-dropdown-dropbar-padding-top`    |
| `@navbar-dropdown-dropbar-margin-bottom` | `@navbar-dropdown-dropbar-padding-bottom` |

***

## Migration from UIkit 3.13 to 3.14

UIkit 3.14 renames the `top` and `bottom` options to `start` and `end` in the [Sticky component](sticky.md).

| Option   | Replace with |
| -------- | ------------ |
| `top`    | `start`      |
| `bottom` | `end`        |

It also deprecates the `position: auto` option from the [Sticky component](sticky.md). Simply use the new `overflow-flip: true` options instead.

| Option           | Replace with          |
| ---------------- | --------------------- |
| `position: auto` | `overflow-flip: true` |

## Migration from UIkit 3.11 to 3.12

UIkit 3.12 deprecates `uk-img` from the [Image component](image.md) for the `<img>` element. Simply use the native `loading="lazy"` attribute instead. This also applies if `uk-img` is used to target adjacent slides within Slideshows or Sliders. Both components, Slideshow and Slider, work with lazy loading images out of the box.

| Attribute | Replace with     |
| --------- | ---------------- |
| `uk-img`  | `loading="lazy"` |

**Important** This change also requires `<img>` elements to have `width` and `height` attributes to prevent layout shifts.

## Migration from UIkit 3.10 to 3.11

UIkit 3.11 adds new `start` and `end` options to the [Parallax component](parallax.md) and deprecates the `viewport` option. Replace the `viewport` option with the `end` option. Simply calculate `1` minus your viewport value and multiply it by `100vh + 100%`. Here are some examples:

| Viewport Value | End Value    |
| -------------- | ------------ |
| `0.6`          | `40vh + 40%` |
| `0.5`          | `50vh + 50%` |
| `0.3`          | `70vh + 70%` |

***

## Migration from UIkit 3.4 to 3.5

In UIkit 3.5 all Less variables and class names that have `xxlarge` in their name got renamed to `2xlarge` for better consistency. Just find and replace these Less variables if you are using a custom Less theme. There is just one class in the [Width component](width.md) which has to be updated in your markup.

| Class              | Replace with       |
| ------------------ | ------------------ |
| `uk-width-xxlarge` | `uk-width-2xlarge` |


***

## Migration from UIkit 3.2 to 3.3

UIkit 3.3 adds a new `uk-container-xlarge` class to the [Container component](container.md) with a width of `1600px` as default value. This is why the class `uk-container-large` changes its width from `1600px` to `1400px`. Update your markup by replacing the following classes.

| Class                | Replace with          |
| -------------------- | --------------------- |
| `uk-container-large` | `uk-container-xlarge` |

***

## Migration from UIkit 3.1 to 3.2

### Text Component

Since UIkit 3.2 adds a new `uk-text-bolder` class to the [Text component](text.md), the class `uk-text-bold` now applies literally a `bold` font weight instead of `bolder`. The `@text-bold-font-weight` variable, which was set to `bolder`, got removed.

***

## Migration from UIkit 3.0 to 3.1

UIkit 3.1 adds the `@deprecated` Less variable. By default, it is set to `false`, and deprecated classes are not compiled into the CSS.

If you want to update your markup later and use the deprecated classes along with the new ones, set the variable to `true` in your custom UIkit theme.

```
@deprecated: true;
```

### Heading Component

The Primary and Hero classes in the [Heading component](heading.md) are deprecated. Update your markup by replacing the following classes.

| Class                | Replace with        |
| -------------------- | ------------------- |
| `uk-heading-primary` | `uk-heading-medium` |
| `uk-heading-hero`    | `uk-heading-xlarge` |

***

## Migration from UIkit 2 to 3

Uikit 3 offers a migration tool that runs in your browser and lists all necessary changes from an existing <a href="https://getuikit.com/v2/">Uikit 2 site</a>. Two options are available to run the tool: Via a bookmark or by including a single JavaScript file. The necessary migration changes are then listed in your browser's console.

### Browser bookmark

The easiest way to use the migration tool is via a bookmark in your browser. You can then run the script on any page that you navigate to by simply clicking the bookmark. Just drag the following link into your browser's bookmark section.

Drag into your bookmark bar <span uk-icon="icon: arrow-right"></span> <a class="uk-button uk-button-primary" href="javascript: (function () { var script = document.createElement('script'); script.setAttribute('src', 'https://getuikit.com/migrate.min.js'); document.body.appendChild(script); }());">UIkit 3 Migration</a>

Alternatively, you can manually create a bookmark with the following code as its URL.

```js
javascript: (function () {
    var script = document.createElement('script');
    script.setAttribute('src', 'https://getuikit.com/migrate.min.js');
    document.body.appendChild(script);
}());
```

### HTML integration

You can also run the migration tool by loading the needed JavaScript on your website. This way the migration script will always be loaded on your website. Remember to remove this when you have completed the migration. Add the following line just before the closing `</body>` tag.

```html
<script src="https://getuikit.com/migrate.min.js"></script>
```

### Usage

To start the migration, replace the UIkit 2 files of your website with their UIkit 3 equivalents (both JS and CSS) and run the migration tool using one of the solutions listed above. To learn how to change your markup, open the developer console of your browser. You see a list of warnings and notices that tell you what to change. You can click the arrows next to any message to see more details about the necessary changes.

![Console output](images/migration-console.gif)

Every notice or warning message tells you what to change, including a list of all affected HTML elements. More complex changes are explained with examples that are easy to follow. The best way to migrate is to fix one component after another. That way you can see if the error messages are gone after a page reload and also see the changes on your site.

### Warnings

Warnings highlight all CSS classes or JavaScript attributes that are not supported anymore or have changed in UIkit 3. These warnings have to be fixed to migrate your website to UIkit 3.

### Notices

Notices highlight potential issues that might not break your site. Some notices might not require a change at all. This is caused by the fact that some names from UIkit 2 still exist in UIkit 3, but now belong to a different component or carry different semantics. This can't be detected by the selectors we use to determine if this is a correct markup, so you need to take a look into it and decide if you already have changed it or still need to fix it.
