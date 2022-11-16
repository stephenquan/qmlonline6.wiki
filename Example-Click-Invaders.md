```qml
import QtQuick
import QtQuick.Controls

Page {
    background: Rectangle { color: "#8899aa" }
    ListModel {
        id: invaders
        function add() {
            let ix = Math.floor(Math.random() * 500);
            let iy = Math.floor(Math.random() * 500);
            let ia = Math.floor(Math.random() * 360);
            append({ix, iy, ia});
        }
        Component.onCompleted: add()
    }
    Repeater {
        model: invaders
        delegate: Invader {
            x: ix
            y: iy
            rotation: ia
            onClicked: Qt.callLater(invaders.remove, index)
        }
    }
    Timer {
        interval: invaders.count * 100
        repeat: true
        running: invaders.count < 10
        onTriggered: Qt.callLater(invaders.add)
    }
}

// Invader.qml
import QtQuick
import QtQuick.Controls
Button {
    id: invader
    width: 80
    height: 80
    background: Rectangle {
        color: pressed ? "#68a" : "white"
        border.color: "#ccc"
        border.width: 0.5
    }
    icon.source: "space-invader.svg"
    icon.width: 64
    icon.height: 64
    icon.color: pressed ? "#ff8" : "black"
}

//space-invader.svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 16 16">
<rect x="4" y="4" width="1" height="1"/>
<rect x="10" y="4" width="1" height="1"/>
<rect x="5" y="5" width="1" height="1"/>
<rect x="9" y="5" width="1" height="1"/>
<rect x="4" y="6" width="7" height="1"/>
<rect x="3" y="7" width="2" height="1"/>
<rect x="6" y="7" width="3" height="1"/>
<rect x="10" y="7" width="2" height="1"/>
<rect x="2" y="8" width="11" height="1"/>
<rect x="2" y="9" width="1" height="1"/>
<rect x="4" y="9" width="7" height="1"/>
<rect x="12" y="9" width="1" height="1"/>
<rect x="2" y="10" width="1" height="1"/>
<rect x="4" y="10" width="1" height="1"/>
<rect x="10" y="10" width="1" height="1"/>
<rect x="12" y="10" width="1" height="1"/>
<rect x="5" y="11" width="2" height="1"/>
<rect x="8" y="11" width="2" height="1"/>
</svg>
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAHtXicnZPRbpswFIbveQqL3STTBiRpKGFJJ7VXk1ppqfoCjnHAKtjMmEBU5d13DISQpCxoqEVw/B38/398WJIKqdBarXNG3g129mo9Ca6kiDPD+I1Dij4MBNcGk/dQipwHPnqlRGEexrCGiIiF9JH5xfMWC4xNdKjwZ5apFxHQuGnXF4NWxnc4oDJri9ucE8UERzgIRuMOra+YKsRKtEIvWEXWNhZCjqpHiXkgEuC/ornjjH9cd+3/qwv/u2vmXnbhNKU8GH2w8hvsCf/40CEO7dOTgIw55coSXD/DbhTiqEwbJ/SVphQrKjs5JDrFT4KDKg2B9dGveukiuxJ6yrPKHir7s4oUCuvwYQGfLYDIGI6ClrhWFsFx/KxljY4qLEkTsaPglwe0HF8Yru9vLDkTxTh8YYc7XiwC50lBrhPHaTFZReAjJXN6KuacMx5etS6htYUEf5MsDKnslw15H+M+GIZtH7Oz/iTxxRj0TsVjrhSc19pY50xX7wULVOQjr1YVURZGqn3tmaHWQDNLqaRZRgP0E6bK9WCkYLyKiClqtuRGSK26HT5CyNViI8Wx5p0fhRHBrUzkksDBMbMUE/q90W9lu9A8QU27e3cqHe10a59o3m69SvMmBr9mHfTVTsYSbqhMYp6tzEip1LftoiisYmYJGdpTx3FsLQjtGC0eRbkyHeSgiQt/5oOxlBAfguKdifbVvZK7MidmE7p+tDvgxBlKzitwfhtcDAVrkW4L3veBswq8b8FpH+hegLMbtgd8clqB3slNr52aXAz1vbjtezL4kzWoXQ3bfAjZZDQIHb5/fYx0ireS926SehIe/gIYzihb)
