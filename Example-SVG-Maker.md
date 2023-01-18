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
            text: `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 16 16">
<path stroke="orange" stroke-width="2" fill="none" d="
M 8 8
m -6 -6
l 12 0
l 0 12
l -12 0
l 0 -12
z
"/>
<path stroke="blue" stroke-width="2" fill="none" d="
M 8 8
m -4 -4
l 8 0
l 0 8
l -8 0
l 0 -8
z
"/>
<path stroke="red" stroke-width="2" fill="none" d="
M 8 8
m -2 -2
l 4 0
l 0 4
l -4 0
l 0 -4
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

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAIV3ic3VXdb5swEH/nrzi5b+tCgFYVQk2ltdu0Sau6rlX3Ghcc8GowMk5IOvV/3zmACzSt2mlPsyzwffzu8H3B81IqDZf6csnjO4cPSPdMFlpJUY353+hGLnXlfKcpg98O4LqKUVHccFa3DLN4EkFlBZZd80RnEZRUsUK7WwqmEFh5xniaaavQkFbaeDqlyl0xpXlMhdsaDLyXlEopeLyJeqIPoqab6qKwqGu21p8SrntX6K6hW9FAYJgRzI+rVQrrXBTVjGRal9F0Wte1Wx+4UqXTwPO8KWoQWGEQTuV6RjzwwD/CTU6c45Li9SuM8x2bEalokTLS0pPtxWYkILDgQsxIIQsUJjPinEMIoZPD5Ai3I8APwMMX2g3wNbEknpx7h0zHjm7F8k1uDnGjwbA1GxonHTEJd7pQLHmLhwA3mjtsjRpvk45A360HE8mT+SALC6xSd0FzLjC75CP7RW+WcEWLCs5lIclT3VLyQl/xexaB/1gyD87j87OiOetVwXpUrRPo3j0DtIgzqSpbcWeoz5RFDtkWdUvju1TJZYFF9oPFGvMv2KgAb6VKmHJjKSTaI3thHJJdCl0fDGQdSmNpVc23kNGlzSppkvAi7aO/5o/93e8FbGmq42zAr+RSxRjQeUI1jbhBmlTtY1u8n8O+7R/XHHbG/FWBfwcHOCoObQL6Y+P/i79m+Tj8eYlTjOufjac2EzY4vQnY1/7SDtROvZmoT/V3JbwfWdO7XTyfKL1UAX81IQOzzYRUmBYwTAKb7bObJnhsrtKcm9FSZ1yz7azocP4Y6PeAvgXuMTbENTD/1bgds8kso3UuEwzNNr7uNRdsoPTwqiSYzisVW/X/pP8sQc+3qEXnUpqSW1BRPff5XTs//AGF+EO6)