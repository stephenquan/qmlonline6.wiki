# Example Usage

The following example shows the definition of a simple list model defined in a file called ContactModel.qml and another component can display the model data in a ListView, like this:

```qml
import QtQuick
import QtQuick.Controls

Page {
    ListView {
        anchors.fill: parent
        model: ContactModel {}
        delegate: Frame {
            width: ListView.view.width - 20
            background: Rectangle {
                color: index & 1 ? "#ddd" : "#ccc"
                border.color: "#aaa"
            }
            ItemDelegate {
                text: name + ": " + number
            }
        }
        ScrollBar.vertical: ScrollBar {
            width: 20
            policy: ScrollBar.AlwaysOn
        }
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

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAADOnicjVLbTsMwDH3PV1idxAuiG7uB+oIYFwkEgjEJnrPEtNFyGWm2bkL7dxKourVsCD+0OXZ8Yh9bqLmxDsZuvBBsRkQNxldGO2tkTsgzTRE+CXh7ELl7FViUMBjVLDM2j9+FlAnMqUXtqqAyHL03cFHmHgOCz00V9hBT6jCBW0sV7rAGKwR3WVK9GS/D59sJJ9Dt1O5OKZul1iw0T+AFmaM6lU2+YMxIYxMQmuMKjuAULiBqcc4jSPyBMRb9Spkay9HGZWbUopTWL21q6M6hui772lOAw5VLQIdujyHyfP6nF2qK9gDn9jRhfh5yRG28ROsEo17Zyrdfu4ZKcyMFW+9kxZeyoOv8STee25ANIe12bXDxh5KNJSEkDKcca7UgNxKVX4KdikK7vtWRXxGYKOGyrYA/vfvgYDCAXnfYj8i2jD/Z7k2mYWRNoQ+wnfe7w3+zTaiCN5HjAa5O/6wXVdJ8ARK/2Fk=)

