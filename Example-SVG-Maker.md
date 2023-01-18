```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
Page {
    ScrollView {
        id: scrollView
        width: parent.width / 2
        height: parent.height
        ScrollBar.vertical.width: 20
        ScrollBar.vertical.policy: ScrollBar.AlwaysOn
        TextEdit {
            id: textEdit
            text: `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20">
<path stroke="blue" stroke-width="2" fill="none" d="
M 4 4
L 16 4
L 16 16
L 4 16
z
"/>
</svg>`
            font.family: "DejaVu Sans Mono"
            font.pointSize: 10
        }
    }
    Frame {
        x: parent.width - width - 10
        anchors.verticalCenter: parent.verticalCenter
        background: Rectangle {
            border.color: "#8c8"
            border.width: 2
            color: "transparent"
        }
        padding: 2
        Image {
            id: scratch
            source: `data:image/svg+xml,` + textEdit.text
        }
    }
    
    Frame {
        x: parent.width * 3 / 4 - width / 2
        anchors.verticalCenter: parent.verticalCenter
        background: Rectangle {
            border.color: "#8c8"
            border.width: 2
            color: "transparent"
        }
        padding: 2
        Item {
            implicitWidth: scratch.width * 20
            implicitHeight: scratch.height * 20
            Image {
                anchors.fill: parent
                source: `data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20">
<rect x="0" y="0" width="20" height="20" fill="white"/>
<rect x="10" y="0" width="10" height="10" fill="#eee"/>
<rect x="0" y="10" width="10" height="10" fill="#eee"/>
</svg>`
                fillMode: Image.Tile
            }
            Image {
                id: preview
                anchors.fill: parent
                source: `data:image/svg+xml,` + textEdit.text
                smooth: false
            }
        }
    }
}
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAHgHic3VVdb9owFH3Pr7Dct3XNB0VVFZVKa7dpk4q2jqp7xSQm8XDsyHEIdOK/75okJgFaIW1Ps1Ac33uOY5/7ActyqTR61I8lixYO6y3deym0krzYtz+QtSx14XwnCUW/HQRjEgGQPzNaNQYzWByiwjqsuWKxTkOUE0WFdrcr5KGB9aeUJam2gHppvfWX7ohyl1RpFhHuNhsO/LdAueQsWocd1wdekXXxTVjWE13pTzHTnSu019CNq+cwxhBNb4plglYZF8UIp1rnoedVVeVWl65UiTfwfd8DBEZLEOFOrkbYRz4cFn741rnJCVy/AJ0XdIRnvKS4WV1srzXCA4zmjPMRFlKAMx5hZ4yGaOg8oOCqnYIrmIdmenGwB9uaT95Oe8edQzjdOckYBxnwR/qLPJdoQkSBxlJIfIjNJRN6wl5oiIKdthtn9/ysSEY7cq32wnqB2rmzARFRKlVhQ3MPeKoss2+2rBmJFomSpYBo/KCRJiLhdC9SM6liqtxIcgn74bPr6BofA7QJ0/O1LK1AkvoseO/SZuQkjplIuuyv2a4QukkDuU90lPbshSxVBIJOY6JJyAzThOoc8uf9FJ3bRHPNy1HNTxL+HbqEmhraAHTr6//TX9NsX/4sh3Jn+mf9pSYSVpxOq+iivzSdp4XXrecQfyzgXWVNvbZ6HoDeyoC/ayUKwoKMEaP19tl2EHitr1K/1+2kSpmm217R8oJ9YtAhBpZ4RmmfV9OCk3lHepMZBjWWMUiz1dd9Ypz2QJuTgmAqL1d02f3L+WcBer1ELTuT0qTcnPDiteO35bz5AybMDHQ=)