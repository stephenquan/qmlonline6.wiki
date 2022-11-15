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
                onClicked: listView.currentIndex = index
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

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAADg3icjVLJTsMwEL37K0a5ItKqGygSB1pAKgJBqQRn150mFl6K43RR1X/HbqNsbRGWEnsWP795M1wutbEwsZOMs2/Ca2Y40soaLVJC3mmMsCPg1gtP7SfHdW76xecRiNxdOKliiTZpuOBCRLCkBpUtglLP0Xn9A5TZV2/Bbl+EnYkxtRjBk6ESK0/5teZzm0QFkXDlfwcnXEOnXcsdW5QPOVoDpgJ1ZHfEOMmxuLERKM/jCoIIArepTM7QnKRqNRJOOKzoEbLMePCxmuMG7oD7vXaxLLs8TZnTXQypCVdoLGfUiVX4zsvRKHypHZNt5VZ4L9Z0m76pM88lPE6E+1ydH8gsVbFoqsW00MYVf0hLLaKYiQyDM2ALzbI0AmsyJMfInpBWq9bs8EeKxrQR4huaj0IxaY8CpVOvQsY3wvEYurGCqeQ2KTkcu+KC/X4fup1BLyAltT/RnnWiYGj0Wl1Au+11Bv9Gm1IJXzzFC1jt3k03KKT5BRic8js=)

