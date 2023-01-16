```qml
import QtQuick
import QtQuick.Controls
Page {
    id: game
    property point pt: Qt.point(10, 10)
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
        running: game.activeFocus
        interval: 500
        onTriggered: move()
    }
    Frame {
        visible: !game.activeFocus
        anchors.centerIn: parent
        Text {
            text: qsTr("Click to Continue")
        }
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

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAF7HichVRLb9swDL7nV3A5OVsqJAN28dYCRYsCw1agzbLTsINq07YwRfIkOolX9L9XkhPHSexOB8Miv48P8SFWpTYEj/RYieTPSBxd2Y1WZLS0oweeIzyPwB2RxpDzFYZLaXSJhmootVAEJcWOy8Ilms+mMJ9N+nCpMF3gFE5hHpSglD/EP4zh4+xcu+kXF60400llYyBTnYQqhaUvwfMVrPQaHegX/B7GPOm0PkAWWCInNPAM4e7PSqco4wBsZQtMiKtc7p9tf7ZxA7/lxNkW3rdpHqHqLqoeQm1ESi7hXl2BIi9oQJloqV0Fxtq4EHHc6l5Gh29fAi74kvqjroOqN9ShMAdD3IdnMB13IlqKlX/3FmZCKTolDsJKKaHypkcZT0is8c63QotwRUWz5q5gn2azVqrV0og8R+czDm0RTTqu74yz1nG9FlY8Sdea7wbdcJUU2liWoPf3Vbn34cb9t4AlbumkOciJYvhrlyYa30g3gUAa/BAKVeF40lune11ZvDbIO7b2vjMh5ZlfrYJpn2ejYZk2CV4fcjhKPauU02i1e5SOF5FBFAaISVQ5FXDl5tjPNlw2g8VsITKKJp9bih8RVla2iErqiL2loGoNucXRgM9MhAa8hHtOBVsJFTU/fBsFxQfvn239RpnC5phWD9HqHa1uaMWO1uT/DWvLtPqOGT0YtHbfH7bJo91iF2GNTbqche/vN0nnnJ/lmwS3Uy/mx4xbvVH/43jKyyuI97OO)