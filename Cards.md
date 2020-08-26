# Cards

Modeling on InspectIO is mainly done with colored Cards. The color codes are inspired by Event Storming sticky colors. This makes it easier to switch between digital and offline Event Stormings. 

## Adding a Card
Cards can be dragged from the left sidebar. A legend helps with mapping colors to different concepts like events, commands and aggregates.

## Writing on Cards

When writing on a card a toolbar shows up with text formatting options. Besides common options like changing text size and color, you can also insert icons (by clicking on the heart icon in the toolbar), links and horizontal rules.

### Horizontal rulers
A horizontal ruler on a Card has special meaning. It divides the name of the Card from it's details. The name of the card is used to reference it in the card tree (in the left sidebar) and for history entries. When you select a card and press **Ctrl+F** (Cmd+F on Mac), the Card is looked up in the card tree using it's name. This way you can quickly find Cards with the same name on a large board.

After a horizontal ruler text alignment switches from **centered** to **left aligned** like shown in the example:

![Autosize](https://github.com/event-engine/inspectio/blob/master/assets/hr_and_autosize.gif)

### Autosize

Card size changes automatically according to the text. Wrodwrap is used for automatic line breaks. This means, that as long as words are not longer than the currently available width, only the height of a Card will change. You can manually resize a Card to adjust the width. If you press **Ctrl-Key** (Cmd on Mac) while resizing, the aspect ratio of the card is fixed.

## Connecting Cards

![Connect Cards](https://github.com/event-engine/inspectio/blob/master/assets/connect_with_arrow.gif)