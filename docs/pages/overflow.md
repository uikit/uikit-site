# Overflow

<p class="uk-text-lead">Control how content overflows its container and create scrollable areas with faded edges.</p>

## Usage

The Overflow component provides different classes to modify an element's overflow behavior.

| Class                 | Description                                                                                                                                                        |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `.uk-overflow-hidden` | Add this class to clip content that exceeds the dimensions of its container.                                                                                       |
| `.uk-overflow-auto`   | Add this class to create a container that provides a horizontal or vertical scrollbar whenever the element's content is wider or taller than the container itself. |

**Note** The `.uk-overflow-auto` class is useful for wide tables and `<pre>` elements on small screens.

```example
<div class="uk-overflow-auto">
    <table class="uk-table uk-table-striped uk-table-condensed uk-text-nowrap">
        <thead>
            <tr>
                <th>Table Heading</th>
                <th>Table Heading</th>
                <th>Table Heading</th>
                <th>Table Heading</th>
                <th>Table Heading</th>
                <th>Table Heading</th>
                <th>Table Heading</th>
                <th>Table Heading</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>Table Data</td>
                <td>Table Data</td>
                <td>Table Data</td>
                <td>Table Data</td>
                <td>Table Data</td>
                <td>Table Data</td>
                <td>Table Data</td>
                <td>Table Data</td>
            </tr>
            <tr>
                <td>Table Data</td>
                <td>Table Data</td>
                <td>Table Data</td>
                <td>Table Data</td>
                <td>Table Data</td>
                <td>Table Data</td>
                <td>Table Data</td>
                <td>Table Data</td>
            </tr>
        </tbody>
        <tfoot>
            <tr>
                <td>Table Footer</td>
                <td>Table Footer</td>
                <td>Table Footer</td>
                <td>Table Footer</td>
                <td>Table Footer</td>
                <td>Table Footer</td>
                <td>Table Footer</td>
                <td>Table Footer</td>
            </tr>
        </tfoot>
    </table>
</div>
```

***

## Fade

Add the `.uk-overflow-fade-x` or `.uk-overflow-fade-y` class to create a container that scrolls horizontally or vertically when its content is wider or taller than the container. The faded edges indicate that more content is available, and the scrollbar is hidden. This is especially useful for navigations that should not wrap onto another line.

| Class                 | Description                                                      |
| --------------------- | ---------------------------------------------------------------- |
| `.uk-overflow-fade-x` | Enables horizontal scrolling and fades the left and right edges. |
| `.uk-overflow-fade-y` | Enables vertical scrolling and fades the top and bottom edges.   |

```html
<div class="uk-overflow-fade-x">…</div>
```

By default, flex-based navigation like a [Subnav](subnav.md) or [Tab](tab.md) wraps onto the next line instead of overflowing its container. To make it scroll, add the `.uk-flex-nowrap` class from the [Flex component](flex.md) to the navigation.

```html
<div class="uk-overflow-fade-x">
    <ul class="uk-subnav uk-flex-nowrap">
        <li><a href="">…</a></li>
        <li><a href="">…</a></li>
        <li><a href="">…</a></li>
    </ul>
</div>
```

```example
<div class="uk-overflow-fade-x">
    <ul class="uk-subnav uk-flex-nowrap">
        <li class="uk-active"><a href="#">Active</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
    </ul>
</div>
```

If a navigation applies a style to the list itself, like the bottom border of the [Tab component](tab.md), add the `.uk-min-width-max-content` class from the [Width component](width.md) to the list. The list then grows to the full width of its items instead of ending at the edge of the container, so the border extends across all items.

```html
<div class="uk-overflow-fade-x">
    <ul class="uk-tab uk-flex-nowrap uk-min-width-max-content">
        <li><a href="">…</a></li>
        <li><a href="">…</a></li>
        <li><a href="">…</a></li>
    </ul>
</div>
```

```example
<div class="uk-overflow-fade-x">
    <ul class="uk-tab uk-flex-nowrap uk-min-width-max-content">
        <li class="uk-active"><a href="#">Active</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
        <li><a href="#">Item</a></li>
    </ul>
</div>
```

If the items have a set width, like in a [Grid](grid.md) with `.uk-child-width-1-3`, don't add `.uk-min-width-max-content`, because the item widths are relative to the list. Instead, add the `.uk-flex-none` class to the items to prevent them from shrinking.

```html
<div class="uk-overflow-fade-x">
    <div class="uk-grid uk-child-width-1-3 uk-flex-nowrap">
        <div class="uk-flex-none">…</div>
        <div class="uk-flex-none">…</div>
    </div>
</div>
```

```example
<div class="uk-overflow-fade-x">
    <div class="uk-grid uk-grid-collapse uk-child-width-1-3 uk-flex-nowrap uk-text-center">
        <div class="uk-flex-none">
            <div class="uk-tile uk-tile-muted uk-padding">Tile</div>
        </div>
        <div class="uk-flex-none">
            <div class="uk-tile uk-tile-default uk-padding">Tile</div>
        </div>
        <div class="uk-flex-none">
            <div class="uk-tile uk-tile-muted uk-padding">Tile</div>
        </div>
        <div class="uk-flex-none">
            <div class="uk-tile uk-tile-default uk-padding">Tile</div>
        </div>
        <div class="uk-flex-none">
            <div class="uk-tile uk-tile-primary uk-padding">Tile</div>
        </div>
        <div class="uk-flex-none">
            <div class="uk-tile uk-tile-secondary uk-padding">Tile</div>
        </div>
        <div class="uk-flex-none">
            <div class="uk-tile uk-tile-muted uk-padding">Tile</div>
        </div>
    </div>
</div>
```

***

## Fade animate

By default, both edges are always faded. Add the `.uk-overflow-fade-animate` class to only fade an edge if more content is available in that direction. The fade is removed at the start and end of the scrolling area and if the content doesn't overflow. This is useful for finite scrolling areas, so the first and last items are fully visible.

```html
<div class="uk-overflow-fade-x uk-overflow-fade-animate">…</div>
```

```example
<div class="uk-margin-medium">
    <div class="uk-overflow-fade-x uk-overflow-fade-animate">
        <ul class="uk-subnav uk-flex-nowrap">
            <li class="uk-active"><a href="#">Active</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
        </ul>
    </div>
</div>

<div class="uk-margin-medium">
    <div class="uk-overflow-fade-x uk-overflow-fade-animate">
        <ul class="uk-tab uk-flex-nowrap uk-min-width-max-content">
            <li class="uk-active"><a href="#">Active</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
        </ul>
    </div>
</div>

<div class="uk-margin-medium">
    <div class="uk-overflow-fade-x uk-overflow-fade-animate">
        <div class="uk-grid uk-grid-collapse uk-child-width-1-3 uk-flex-nowrap uk-text-center">
            <div class="uk-flex-none">
                <div class="uk-tile uk-tile-muted uk-padding">Tile</div>
            </div>
            <div class="uk-flex-none">
                <div class="uk-tile uk-tile-default uk-padding">Tile</div>
            </div>
            <div class="uk-flex-none">
                <div class="uk-tile uk-tile-muted uk-padding">Tile</div>
            </div>
            <div class="uk-flex-none">
                <div class="uk-tile uk-tile-default uk-padding">Tile</div>
            </div>
            <div class="uk-flex-none">
                <div class="uk-tile uk-tile-primary uk-padding">Tile</div>
            </div>
            <div class="uk-flex-none">
                <div class="uk-tile uk-tile-secondary uk-padding">Tile</div>
            </div>
            <div class="uk-flex-none">
                <div class="uk-tile uk-tile-muted uk-padding">Tile</div>
            </div>
        </div>
    </div>
</div>
```

***

## Fade size

Set the `--uk-overflow-fade-size` CSS variable to customize the size of the fade.

```html
<div class="uk-overflow-fade-x" style="--uk-overflow-fade-size: 20px">…</div>
```

```example
<div class="uk-overflow-fade-x" style="--uk-overflow-fade-size: 20px">
    <div class="uk-grid uk-grid-collapse uk-child-width-1-3 uk-flex-nowrap uk-text-center">
        <div class="uk-flex-none">
            <div class="uk-tile uk-tile-muted uk-padding">Tile</div>
        </div>
        <div class="uk-flex-none">
            <div class="uk-tile uk-tile-default uk-padding">Tile</div>
        </div>
        <div class="uk-flex-none">
            <div class="uk-tile uk-tile-muted uk-padding">Tile</div>
        </div>
        <div class="uk-flex-none">
            <div class="uk-tile uk-tile-default uk-padding">Tile</div>
        </div>
        <div class="uk-flex-none">
            <div class="uk-tile uk-tile-primary uk-padding">Tile</div>
        </div>
        <div class="uk-flex-none">
            <div class="uk-tile uk-tile-secondary uk-padding">Tile</div>
        </div>
        <div class="uk-flex-none">
            <div class="uk-tile uk-tile-muted uk-padding">Tile</div>
        </div>
    </div>
</div>
```

***

## Offset

A scrollable container clips its content in both directions, even if it only scrolls in one direction. This also clips shadows and other decorations that extend beyond the edges of the container. To prevent this, add the `.uk-overflow-offset-y` class for horizontal or the `.uk-overflow-offset-x` class for vertical scrolling areas. It extends the clipping area without affecting the layout.

| Class                   | Description                                                             |
| ----------------------- | ----------------------------------------------------------------------- |
| `.uk-overflow-offset-y` | Prevents clipping at the top and bottom of a horizontal scrolling area. |
| `.uk-overflow-offset-x` | Prevents clipping at the left and right of a vertical scrolling area.   |

```html
<div class="uk-overflow-offset-y">
    <div class="uk-overflow-fade-x">…</div>
</div>
```

```example
<div class="uk-overflow-offset-y">
    <div class="uk-overflow-fade-x">
        <div class="uk-grid uk-child-width-1-3 uk-flex-nowrap uk-text-center">
            <div class="uk-flex-none">
                <div class="uk-card uk-card-default uk-card-hover uk-card-body">Card</div>
            </div>
            <div class="uk-flex-none">
                <div class="uk-card uk-card-default uk-card-hover uk-card-body">Card</div>
            </div>
            <div class="uk-flex-none">
                <div class="uk-card uk-card-default uk-card-hover uk-card-body">Card</div>
            </div>
            <div class="uk-flex-none">
                <div class="uk-card uk-card-default uk-card-hover uk-card-body">Card</div>
            </div>
            <div class="uk-flex-none">
                <div class="uk-card uk-card-primary uk-card-hover uk-card-body">Card</div>
            </div>
            <div class="uk-flex-none">
                <div class="uk-card uk-card-secondary uk-card-hover uk-card-body">Card</div>
            </div>
            <div class="uk-flex-none">
                <div class="uk-card uk-card-default uk-card-hover uk-card-body">Card</div>
            </div>
        </div>
    </div>
</div>
```

**Note** The negative horizontal margins of `.uk-overflow-offset-x` can cause a horizontal page scrollbar if a vertical scrolling area is placed near the edges of the viewport.

***

## Fade outside

Add the `.uk-overflow-fade-outside` class to move the clipping area and the fade outside the content bounds. This way, the first and last items are fully visible at the start and end of the scrolling area without using the animate modifier. Combine it with the `.uk-overflow-offset-*` class to prevent clipping perpendicular to the scroll direction.

```html
<div class="uk-overflow-offset-y">
    <div class="uk-overflow-fade-x uk-overflow-fade-outside">…</div>
</div>
```

```example
<div class="uk-margin-medium">
    <div class="uk-overflow-offset-y">
        <div class="uk-overflow-fade-x uk-overflow-fade-outside">
            <ul class="uk-subnav uk-subnav-pill uk-flex-nowrap uk-min-width-max-content">
                <li class="uk-active"><a href="#">Active</a></li>
                <li><a href="#">Item</a></li>
                <li><a href="#">Item</a></li>
                <li><a href="#">Item</a></li>
                <li><a href="#">Item</a></li>
                <li><a href="#">Item</a></li>
                <li><a href="#">Item</a></li>
                <li><a href="#">Item</a></li>
                <li><a href="#">Item</a></li>
                <li><a href="#">Item</a></li>
                <li><a href="#">Item</a></li>
                <li><a href="#">Item</a></li>
                <li><a href="#">Item</a></li>
                <li><a href="#">Item</a></li>
                <li><a href="#">Item</a></li>
                <li><a href="#">Item</a></li>
                <li><a href="#">Item</a></li>
                <li><a href="#">Item</a></li>
            </ul>
        </div>
    </div>
</div>

<div class="uk-margin-medium">
    <div class="uk-overflow-offset-y">
        <div class="uk-overflow-fade-x uk-overflow-fade-outside">
            <div class="uk-grid uk-child-width-1-3 uk-flex-nowrap uk-text-center">
                <div class="uk-flex-none">
                    <div class="uk-card uk-card-default uk-card-hover uk-card-body">Card</div>
                </div>
                <div class="uk-flex-none">
                    <div class="uk-card uk-card-default uk-card-hover uk-card-body">Card</div>
                </div>
                <div class="uk-flex-none">
                    <div class="uk-card uk-card-default uk-card-hover uk-card-body">Card</div>
                </div>
                <div class="uk-flex-none">
                    <div class="uk-card uk-card-default uk-card-hover uk-card-body">Card</div>
                </div>
                <div class="uk-flex-none">
                    <div class="uk-card uk-card-primary uk-card-hover uk-card-body">Card</div>
                </div>
                <div class="uk-flex-none">
                    <div class="uk-card uk-card-secondary uk-card-hover uk-card-body">Card</div>
                </div>
                <div class="uk-flex-none">
                    <div class="uk-card uk-card-default uk-card-hover uk-card-body">Card</div>
                </div>
            </div>
        </div>
    </div>
</div>
```

Set the `--uk-overflow-fade-size-outside` CSS variable to customize how far the fade extends outside the content.

```html
<div class="uk-overflow-fade-x uk-overflow-fade-outside" style="--uk-overflow-fade-size-outside: 50px">…</div>
```

```example
<div class="uk-overflow-offset-y">
    <div class="uk-overflow-fade-x uk-overflow-fade-outside" style="--uk-overflow-fade-size-outside: 50px">
        <div class="uk-grid uk-child-width-1-3 uk-flex-nowrap uk-text-center">
            <div class="uk-flex-none">
                <div class="uk-card uk-card-default uk-card-hover uk-card-body">Card</div>
            </div>
            <div class="uk-flex-none">
                <div class="uk-card uk-card-default uk-card-hover uk-card-body">Card</div>
            </div>
            <div class="uk-flex-none">
                <div class="uk-card uk-card-default uk-card-hover uk-card-body">Card</div>
            </div>
            <div class="uk-flex-none">
                <div class="uk-card uk-card-default uk-card-hover uk-card-body">Card</div>
            </div>
            <div class="uk-flex-none">
                <div class="uk-card uk-card-primary uk-card-hover uk-card-body">Card</div>
            </div>
            <div class="uk-flex-none">
                <div class="uk-card uk-card-secondary uk-card-hover uk-card-body">Card</div>
            </div>
            <div class="uk-flex-none">
                <div class="uk-card uk-card-default uk-card-hover uk-card-body">Card</div>
            </div>
        </div>
    </div>
</div>
```

***

## Drag

Add the `uk-overflow-drag` attribute to a scrolling container to scroll it by dragging with a mouse.

```html
<div class="uk-overflow-fade-x" uk-overflow-drag>…</div>
```

```example
<div class="uk-margin-medium">
    <div class="uk-overflow-fade-x uk-overflow-fade-animate" uk-overflow-drag>
        <ul class="uk-subnav uk-subnav-pill uk-flex-nowrap uk-min-width-max-content">
            <li class="uk-active"><a href="#">Active</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
            <li><a href="#">Item</a></li>
        </ul>
    </div>
</div>

<div class="uk-margin-medium">
    <div class="uk-overflow-fade-x uk-overflow-fade-animate" uk-overflow-drag>
        <div class="uk-grid uk-grid-collapse uk-child-width-1-3 uk-flex-nowrap uk-text-center">
            <div class="uk-flex-none">
                <div class="uk-tile uk-tile-muted uk-padding">Tile</div>
            </div>
            <div class="uk-flex-none">
                <div class="uk-tile uk-tile-default uk-padding">Tile</div>
            </div>
            <div class="uk-flex-none">
                <div class="uk-tile uk-tile-muted uk-padding">Tile</div>
            </div>
            <div class="uk-flex-none">
                <div class="uk-tile uk-tile-default uk-padding">Tile</div>
            </div>
            <div class="uk-flex-none">
                <div class="uk-tile uk-tile-primary uk-padding">Tile</div>
            </div>
            <div class="uk-flex-none">
                <div class="uk-tile uk-tile-secondary uk-padding">Tile</div>
            </div>
            <div class="uk-flex-none">
                <div class="uk-tile uk-tile-muted uk-padding">Tile</div>
            </div>
        </div>
    </div>
</div>

<div class="uk-overflow-auto uk-margin-medium" uk-overflow-drag>
    <table class="uk-table uk-table-striped uk-table-condensed uk-text-nowrap">
        <thead>
            <tr>
                <th>Table Heading</th>
                <th>Table Heading</th>
                <th>Table Heading</th>
                <th>Table Heading</th>
                <th>Table Heading</th>
                <th>Table Heading</th>
                <th>Table Heading</th>
                <th>Table Heading</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>Table Data</td>
                <td>Table Data</td>
                <td>Table Data</td>
                <td>Table Data</td>
                <td>Table Data</td>
                <td>Table Data</td>
                <td>Table Data</td>
                <td>Table Data</td>
            </tr>
            <tr>
                <td>Table Data</td>
                <td>Table Data</td>
                <td>Table Data</td>
                <td>Table Data</td>
                <td>Table Data</td>
                <td>Table Data</td>
                <td>Table Data</td>
                <td>Table Data</td>
            </tr>
        </tbody>
        <tfoot>
            <tr>
                <td>Table Footer</td>
                <td>Table Footer</td>
                <td>Table Footer</td>
                <td>Table Footer</td>
                <td>Table Footer</td>
                <td>Table Footer</td>
                <td>Table Footer</td>
                <td>Table Footer</td>
            </tr>
        </tfoot>
    </table>
</div>
```

***

## Overflow Auto


Add the `uk-overflow-auto` attribute to expand an element's height to make it fill the remaining height of a parent container. It provides a vertical scrollbar if its content is higher than the expanded height.

```example
<div class="uk-height-medium">
    <div class="js-wrapper">

        <p>Some content before the overflow auto container.</p>

        <div uk-overflow-auto="selContainer: .uk-height-medium; selContent: .js-wrapper">
            <div class="uk-grid uk-grid-small">
                <div class="uk-width-1-2"><img src="images/light.jpg" width="1800" height="1200" alt=""></div>
                <div class="uk-width-1-2"><img src="images/dark.jpg" width="1800" height="1200" alt=""></div>
                <div class="uk-width-1-2"><img src="images/photo.jpg" width="1800" height="1200" alt=""></div>
                <div class="uk-width-1-2"><img src="images/photo2.jpg" width="1800" height="1200" alt=""></div>
            </div>
        </div>

        <p>Some content after the overflow auto container.</p>

    </div>
</div>
```

It's often used within the [Modal component](modal.md).

```html
<div id="my-id" uk-modal>
    <div class="uk-modal-dialog" uk-overflow-auto></div>
</div>
```

```example
<a class="uk-button uk-button-default" href="#modal-overflow" uk-toggle>Open</a>

<div id="modal-overflow" uk-modal>
    <div class="uk-modal-dialog">

        <button class="uk-modal-close-default" type="button" uk-close></button>

        <div class="uk-modal-header">
            <h2 class="uk-modal-title">Headline</h2>
        </div>

        <div class="uk-modal-body" uk-overflow-auto>

            <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>

            <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>

            <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>

            <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>

            <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>

            <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>

            <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>

            <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>

            <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>

        </div>

        <div class="uk-modal-footer uk-text-right">
            <button class="uk-button uk-button-default uk-modal-close" type="button">Cancel</button>
            <button class="uk-button uk-button-primary" type="button">Save</button>
        </div>

    </div>
</div>
```

You can change the target heights by adding the `selContainer` and `selContent` options to the attribute. [Learn more](javascript.md#component-configuration)

| Option          | Value  | Default            | Description                                                                       |
| --------------- | ------ | ------------------ | --------------------------------------------------------------------------------- |
| `sel-container` | String | `.uk-modal`        | CSS selector for the container element which provides the height.                 |
| `sel-content`   | String | `.uk-modal-dialog` | CSS selector for the element which wraps the inner content to provide its height. |
