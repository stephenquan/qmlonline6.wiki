Alters the colors of the source item by applying an overlay color.

# Properties

 - [cached](https://doc.qt.io/qt-6/qml-qt5compat-graphicaleffects-coloroverlay.html#cached-prop) : bool
 - [color](https://doc.qt.io/qt-6/qml-qt5compat-graphicaleffects-coloroverlay.html#color-prop) : color
 - [source](https://doc.qt.io/qt-6/qml-qt5compat-graphicaleffects-coloroverlay.html#source-prop) : variant

# Detailed Description

The effect is similar to what happens when a colorized glass is put on top of a grayscale image. The color for the overlay is given in the RGBA format.

Source | Effect applied
------ | --------------
![](https://doc.qt.io/qt-6/images/Original_butterfly.png) | ![](https://doc.qt.io/qt-6/images/ColorOverlay_butterfly.png)

# Example

The following example shows how to apply the effect.

```qml
import QtQuick
import QtQuick.Controls
import Qt5Compat.GraphicalEffects

Page {
    Frame {

        Item {
            implicitWidth: 300
            implicitHeight: 300

            Image {
                id: bug
                source: "https://www.arcgis.com/sharing/rest/content/items/185841a46dd1440d87e6fbf464af7849/data"
                sourceSize: Qt.size(parent.width, parent.height)
                smooth: true
                visible: false
            }

            ColorOverlay {
                anchors.fill: bug
                source: bug
                color: "#80800000"
            }
        }

    }
}
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAACdHicfVDLTsMwELznK6xyAQnFqXDbkGvFoyeoOHDeOk68wo4je9MIUP8dpxShtIU57e7YM7uDtnWe2JrWHcq3BEdtunQNeWfC73y2dLYFSh88tBolmLuqUpJCkjxDrdhnwiLuPdih3jcDVqTsgftBVDQokV6xJF2wmyw7Sz8qrDV986MHK/vrN/pYFmzT1Sfz4DovVcEmmqgNBed936fgZY0hlc7yoMFjU3OvAnEZ71YNcYx7Bz7NZ7mYgpiX5VSIrMwXal5tKjEXUC1ycctLIJj84fiCH9F1TWmIxWULPuqm/XD0NTt0en/j1amAdW7IhnynTsgtBtyYKF2BCWN6N05q6YzzT1vlDbyfCQwaqZ0PaYXG/B/dOU4O4jHVizzLswGTo1WOltolu+QLd4Kj3w==)

# Property Documentation

## cached : bool

This property allows the effect output pixels to be cached in order to improve the rendering performance.

Every time the source or effect properties are changed, the pixels in the cache must be updated. Memory consumption is increased, because an extra buffer of memory is required for storing the effect output.

It is recommended to disable the cache when the source or the effect properties are animated.

By default, the property is set to false.

## color : color

This property defines the color value which is used to colorize the source.

By default, the property is set to "transparent".

Output examples with different color values | #
------------------------------------------- | ----------------
![](https://doc.qt.io/qt-6/images/ColorOverlay_color1.png) | ![](https://doc.qt.io/qt-6/images/ColorOverlay_color2.png)
color: #80ff0000                            | color: #8000ff00

## source : variant

This property defines the source item that provides the source pixels for the effect.

> Note: It is not supported to let the effect include itself, for instance by setting source to the effect's parent.