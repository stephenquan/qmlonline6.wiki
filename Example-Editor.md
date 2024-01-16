You can try [Editor Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAFu3ic5VKxTsMwEN3zFVaYGxVEpZKtVFQMlaCAxOw6bmLVsdPLhVKh/Dt201iJ2yKGTnCT/fz83t3TibzQgGSBi0qwdSB612iqFYKWpY/P6U5X6OBwAyze4GiwyeUAtZZrgWHwTFNOvgJiaknZOgVdqSQmL5whVak0b4RpqSEm4dX4djy+G4Wk3tNn0pjQpWy/2xLm66rFHUoVyzSU0UpIGZOCAlfoHpnp3tzfRYJZbL2qXDWdR1uL+cRHLtIMPWa2Bx31lZk85D2F6IMDCkaNrcM67draNsY3wx5aaDPF7vBrbpUmckt35ZNytNqdpp1WPHUbSLfTU9YusGZgMvCbmQHNuSds6zC8jfUQH0LFz9EK4CsOwJM2wevh8Bw3p5AKVVrOEeXcmtRHzDf+iQ+J8DNp68e16BYaHbN/rVx4ROpb138mvAlwesHwrNz/CG+qE37BzWvlfh9ec6qD+hua8no8)

```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
import "qrc:qt5-qml-toolkit"
Page {
    background: Rectangle { color: "#848895" }
    Flickable {
        id: flickable
        anchors.fill: parent
        contentWidth: columnLayout.width
        contentHeight: columnLayout.height
        ScrollBar.vertical: ScrollBar {
            width: 20
            policy: ScrolLBar.AlwaysOn
        }
        ColumnLayout {
            id: columnLayout
            width: flickable.width - 20
            Frame {
                Layout.fillWidth: true
                Layout.preferredHeight: 100
                Layout.margins: 10
                background: Rectangle { }
                TextEdit {
                    anchors.fill: parent
                    text: "TextEdit"
                }
            }
            Frame {
                Layout.fillWidth: true
                Layout.preferredHeight: 100
                Layout.margins: 10
                background: Rectangle { }
                TextArea {
                    anchors.fill: parent
                    text: "TextArea"
                }
            }
            Frame {
                Layout.fillWidth: true
                Layout.preferredHeight: 100
                Layout.margins: 10
                background: Rectangle { }
                CodeEdit {
                    anchors.fill: parent
                    text: "CodeEdit"
                }
            }
        }
    }
}
```