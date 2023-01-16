```qml
import QtQuick
import QtQuick.Controls
Page {
    property point pt: Qt.point(3, 3)
    property point dir: Qt.point(1, 0)
    property int cellSize: 20
    property int w: 20
    property int h: 20
    focus: true
    property list<point> moves: [ ]
    property list<point> body: [ ]
    Repeater {
        model: body
        Rectangle {
            x: modelData.x * cellSize
            y: modelData.y * cellSize
            width: cellSize
            height: cellSize
            color: "orange"
        }
    }
    Rectangle {
        x: pt.x * cellSize
        y: pt.y * cellSize
        width: cellSize
        height: cellSize
        color: "red"
    }
    Timer {
        repeat: true
        running: true
        interval: 500
        onTriggered: move()
    }
    MouseArea {
        anchors.fill: parent
        onClicked: parent.forceActiveFocus()
    }
    function move() {
        if (moves.length > 0) dir = moves.shift();
        body.push(pt);
        if (body.length > 10) body.shift();
        pt.x = Math.min(Math.max(pt.x + dir.x, 0), w);
        pt.y = Math.min(Math.max(pt.y + dir.y, 0), h);
    }
    Keys.onLeftPressed: moves.push(Qt.point(-1, 0))
    Keys.onRightPressed: moves.push(Qt.point(1, 0))
    Keys.onUpPressed: moves.push(Qt.point(0, -1))
    Keys.onDownPressed: moves.push(Qt.point(0, 1))
}
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAFNXichVRNb5wwEL3vr7D2xLYbi23UC20iRYl6aSMl2+RU9eDCAFaNbdnD7tIq/7222RCThdQHBPPemw9mxrzRyiC5x/uW578XfPRJr5VEo4Rd3LEKyN8FcUcbpcFgR7TiEonGzNFp+EjO1+R8NcUquIlomzVJX9E8KQchvvM/kJEP6Sm6nzbXg7lUeWszgqaFMU1wi59D5EvSqB040g/yc57zSxXdC2ULGhiCOZbvT6MKEFngDbYt5MhkJSDi+XPIevoNQ0YP5N1Q5YjVxaxujrXnBbp6J7EaeFXjDJgroVwDlsq4FGE5YE+Ll+dUAS55jdNZdwGaTHUuzdkUn9MzUCyjjB54M/rtJnQi6nAwtlJyWb2yuj6C2THXpI9pOliVfDC8qsDFycIkJKso3K1qLVwZYFFIJvNaGUtLLpwvzQxIjNxdC7cl3lmP0FKZHK5y5Dv44qdx5L9spUOUPEaOovCSJGEwqQBZYU0u3X74nSEX/cBSW/MSk9WnQeJnj+rW1onGyOw9BWhwtHGeguXERejsBbllWNOGy6R/YYckAO99fHrwm7om+7Gsm5N1R1nXy+qjrK//K3SWKvkNSrwzYO1zE2xfx3A7nIXrYRVrtn5w3hSdah71m4J0Tc42Y8WN2sv/abzk6R+GE4Es)