Try it [Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAJWHic1VVbb5swFH7nV5zRl24a5laWNGv60L600iK13aS9zgUXUAhGxoSmU/77jm1Ik5JeNG0PtQD52N+5fN+xk3xRcSHhWl43eTy38h2TnPNSCl7UT9e/0RVvZG1d0ZTBbwtw3PDWrHa2GrSMMy5qcpcXxQQqKlgpN5uXki22sGqYAKQS7I4JwZKfeSKz3pG0yoJPEIAL4T4/leaC5WkmJyBFw3YwV7RkT9JtlxhjBiYuy0GZ/bil8TwVvCmTCdywWNIyLTAg3HKRMIGTmBdcTMA+GMdj+yu0pvYA1rAeBEM5izzOZUdwRmVGFnl5uM30c88705Q+InMyfjZSz3sn8gBd0STJyxTLGmxdLh57+ZxIe/u4PWreiJihCDIvGKmXqb0XpuLMeIJAnZX8QPQAOFTtn5QY0zjDxHe0qIc5NYcF56opLyB6ljVFtV/gaYDf8wcEX0tS4+Sw623X1FdYP1rrN9wbxb07UYPj/+6uyP8+qu/6HKyttWW5LvTXzDrBD9wvirKe2pmU1cR127YlbUi4SN3A8zxXVQfLnLVn/H5qe+BBoB771DoR2CxQizas9FcXN7VxtyvQzJWoU7vNcslsd8vPf+robzn6G8cDxnb9jJv/Zj/F4VQTf1T876iHAT5I3Tr54DhwTgU4Diao8IcYavzLm7OpXfKS9SXU89Vt0aCZTG1rBh4ZQ+hZS3B8zyrgCJxjElkZ+F+0pYwl4FYGzhEJFS5Ucz8iR2iE/XoBAYnAibRvtIFFGlOAo3bVZoGByegFoN42SB3R9005x2ozBGeks4fGGvWhNUoJa1SY0RIuGE1ekaJioul1CCIS4AWlEGI49SptfXxHe9awit1kZzxZvZKspMvVJlkARmVFINQpfBLq16QwpBQ7bI/jE181IdCwSL8dDPFKwrESxdOtGj8LQn8TT4Xbm9DxdTkdO3NGf1l/AP+IUIQ=).

```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
Page {
    RowLayout {
        anchors.fill: parent
        Item {
            Layout.preferredWidth: parent.width * 2 / 3
            Layout.fillHeight: true
            Pane {
                anchors.centerIn: parent
                background: Rectangle { border { color: "#8c8"; width: 2 } }
                implicitWidth: Math.min(parent.width, parent.height) * .8
                implicitHeight: implicitWidth
                padding: 2
                Image {
                    anchors.fill: parent
                    source: "tile.svg"
                    fillMode: Image.Tile
                }
                Image {
                    anchors.fill: parent
                    cache: false
                    smooth: false
                    source: "sample.svg"
                    sourceSize: Qt.size(width, height)
                }
            }
        }
        Item {
            Layout.fillWidth: true
            Layout.fillHeight: true
            Pane {
                anchors.centerIn: parent
                background: Rectangle { border { color: "#8c8"; width: 2 } }
                padding: 2
                Image {
                    anchors.fill: parent
                    cache: false
                    smooth: false
                    source: "sample.svg"
                    sourceSize: Qt.size(width, height)
                }
            }
        }
    }
}

// tile.svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20">
<rect x="0" y="0" width="20" height="20" fill="white"/>
<rect x="10" y="0" width="10" height="10" fill="#eee"/>
<rect x="0" y="10" width="10" height="10" fill="#eee"/>
</svg>

// sample.svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32">

<!-- Car -->
<path stroke="none" fill="skyblue" d="
M 0.8 30
v -10
l 4 -9.5
h 16
l 4 9.5
v 10
h -4.3
v -3
h -15.4
v 3
h -4.3
l 2.5 -5.5
h 5
v -3
h -5
v 3
l -2.5 5.5
l 16.7 -5.5
h 5
v -3
h -5
v 3
l -16.7 5.5
l 2.5 -11.5
h 19
l -3 -7
h -13
l -3 7
l -2.5 11.5
"/>

<!-- Man Head -->
<path stroke="none" fill="peru" d="
M 25.2 2
a 3.5 3.5 0 0 1 0 7
a 3.5 3.5 0 0 1 0 -7
"/>

<!-- Man Body -->
<path stroke="none" fill="navy" d="
M 22 9.5
h 7
l 3 7
a 1.3 1.3 0 0 1 -2.5 1
l -.8 -1.1
v 12
a 1.5 1.5 0 0 1 -3 0
v -8
h -0.5
v 8
a 1.5 1.5 0 0 1 -3 0
v -12
l -.8 1.1
a 1.3 1.3 0 0 1 -2.5 -1
l 3 -7
"/>
</svg>`
```