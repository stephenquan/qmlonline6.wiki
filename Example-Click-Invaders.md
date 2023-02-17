You can [Try this example Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAF33icnVPdbpswFL7nKY7YTTJtQH5HsqaT2qtJjdRWfQHXOMSqsZkxgajKu+8YAnGSdheDQM6vz3c+zuFZrrSBJ/NUcvrm8TM1uFfSaCUKz3skKYN3D/B6JfQt1aqUyRKeGTVEpgJ9QJVQegn+lzheLAjx4dCEP/DCrFXCxDHdXhxTudyRhOmiN25KSQ1XEkiSDIZOtL0EM8BrWMGamG2wEUrpQSNqIhOVYfxXmEXR8Od11v6/ssi/sybzyyyS50wmg3def8Oa+JCDE3HopXuFHEsmTaCklbEaQzqapr1T6DPLGTFMOzxklsUPiEMrSzF2Cb9b1wV3NebUZ5Y9WvZnFq0MseSjg5w5EKTAUbAQn0xAiRAPFtagQxFolqkdw35lwurhRcPt+4VnZ6C4xBN2xOkloDhPBnkdRVEfphsKlmB0yU7GUkou06vUG0ztg5R80TxNmf4cNvLd0X3wvDDsuAv+ZOJiDT7dirvSGJzXtjFnphu94onZLiFuUW0ZT7emVz/Zob6B4y7lmhUFS+AXbtU8xpXC9aq23DC/j3xV2qLul49SeuU8QomCmfNROFUyKFSpKQ6OX+SEsu9H/EGxS/1T0DF9Pj2ZunZc2weYN5u4wfwqsF+/JfqqkneDL6gzIYuVvzUmX4ZhVVVBNQmUTsNxFEWhBQQ7zqo7Va/8CCIYzfHn33o3OW5mA6LAj/LGVl0xa9pwIVa+xHVr9WTlr2GKt4ARRN4aZ8ZRZnh38sKRpzBH+UcjT/BfwLiR54086Q46OcYQ2+TRUVk4Jy36k0auY2wPOEU5CoqudhY4szW6onGv+F6IvFjObv8C0W6TMw==)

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
<path
    stroke="black"
    fill="none"
    d="M 4 4 l 1 0
M 10 4 l 1 0
M 5 5 l 1 0
M 9 5 l 1 0
M 4 6 l 7 0
M 3 7 l 2 0
M 6 7 l 3 0
M 10 7 l 2 0
M 2 8 l 11 0
M 2 9 l 1 0
M 4 9 l 7 0
M 12 9 l 1 0
M 2 10 l 1 0
M 4 10 l 1 0
M 10 10 l 1 0
M 12 10 l 1 0
M 5 11 l 2 0
M 8 11 l 2 0"
/>
</svg>
```