Style text label with inherited font.

| <!-- -->          | <!-- -->                |
| ----------------- | ----------------------- |
| Import Statement: | import QtQuick.Controls |
| Since:            | Qt 5.7                  |
| Inherits:         | Text                    |

**Detailed Description**

Label extends [Text](https://doc.qt.io/qt-6/qml-qtquick-text.html) with styling and [font](https://doc.qt.io/qt-6/qml-qtquick-controls2-control.html#font-prop) inheritance. The default colors and font are style specific. Label can also have a visual [background](https://doc.qt.io/qt-6/qml-qtquick-controls2-label.html#background-prop) item.

*Label*


You can use the properties of Text to change the appearance of the text as desired:

```qml
import QtQuick
import QtQuick.Controls
Page {
    palette.windowText: "navy"
    font.pixelSize: 22
    font.italic: true
    Label {
        text: "Label"
    }
}
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAAo3icy8wtyC8qUQgsCSzNTM7mykTh6jnn55UU5ecUcwUkpqcqVHMpAEFBYk5qSUmqXnlmXkp+eUhqRYmVglJeYlmlElg6DahFryCzIjUnOLMq1UrByAghnFmSmJOZbKVQUlSaChb1SUxKzYGaCwIlENPAwhDjarlqAYjMMrI=)

