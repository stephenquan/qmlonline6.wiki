# Example Usage

The following example shows the definition of a simple list model defined in a file called ContactModel.qml and another component can display the model data in a ListView, like this:

```qml
import QtQuick
import QtQuick.Controls

Page {
    ListView {
        id: listView
        anchors.fill: parent
        model: ContactModel {}
        delegate: Frame {
            width: ListView.view.width - 20
            ItemDelegate {
                width: parent.width
                text: name + ": " + number
                onClicked: {
                    listView.currentIndex = index;
                    listView.forceActiveFocus();
                }
            }
        }
        ScrollBar.vertical: ScrollBar {
            width: 20
            policy: ScrollBar.AlwaysOn
        }
        highlight: Rectangle {
            color: "lightsteelblue"
        }
        focus: true
    }
}

// ContactModel.qml
import QtQuick

ListModel {
    ListElement {
        name: "Bill Smith"
        number: "555 3264"
    }
    ListElement {
        name: "John Brown"
        number: "555 8426"
    }
    ListElement {
        name: "Sam Wise"
        number: "555 0473"
    }
}
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAD3XicjVLbTsJAEH3fr5j0SWMshJumxgdATTQaRRJ9XpaBbtwLbqdcQvh3dwHL3ThJu53Lnjk9M1KPrCPoUCeX4ovJHTduW0POqoyxNz5EmDPw9iwz+pA4WbvBZD8BtQ4XQW5Eal0WD6RSCYy4Q0NFUts++mhowAW9BA/miyLtXRxywgQeHNe41SrYRPYpTQoi8Ti8lkG4hEp5p/aRUN+t0fZgtqBW7FYYBzWEU0rABB4XECUQ+cPkuofuoNSatvLCodfjsFewX5VikbvQ8tH0cQq3IMN58/eVgXUCm4LkGB+syLOz88MLC3bc23x1hZ+oanEXj9GRFNyPoYgdF3pP0pH1/zjbuhU31YTPsldzpF0qh6nyj1fwHQVxM1T7cxBWWedlXZZlhKh6KsfoCNgg/HYC5HJkq8yCsVJpZ43ib6329pixsCrrJSt2+F6h9hPYIhNG7Hm0/MJCV0tKNxxW8/bJer0O1UqjFrENtT/RnmxqoOXsxJxAu65VGv9G63INnzLDE1jl2lU1KqT5AZfOBRc=)

