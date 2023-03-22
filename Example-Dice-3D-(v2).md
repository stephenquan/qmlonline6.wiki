You can [Try the Example Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAORHic3VXfT9swEH7PX2GFF5C2NE3SLgSKxKgmIcE26LSXaQ+u6yYWiZ05Di1M/O+7/GjahJSFqQgxq0qT8/nzd9+dzyyKhVToSl2ljNxorPZpnAmupAiTpv0C34lUNc32WPuKfYp+awjGFJMbX4qUzzx0TYnC3A9hDhERCukhfc91XPdwoKOH3P2zmK1WZoPBqgTWzE5DwemEUE6ruTGTgMcEx+EF8wMFoDiaMsrVWYF9pQzpT/F+3zDfodrjoNytZcfVrhzMNeOEZX6IRRDbRKSSUGA/ZoT2jeTW1zcQn/Qe5t5HiKYhlddC4SwC485DfdfsimFvw0CHnTGcbRjvu2NYrRjLZ/EYbMOo81i/fZEqEL7EccDIGY6oxC3ZI/nEpusnCUVc8wuFuDlVWfpbsg1CuKZ5hO4hMaZpNngUz++MLuzxxu6Yk0DIxJizMPRQjCXd2LI4JHkJb6/pgvfT/MuDkkZTKk85KJoptsFCYelT1YgpliKmUkFYeiPjeuUDgsSJhypM45zPGWdqjSJTzhn3PaRkurbOpYg89MECuZTw0FqsWSpzoEJD8wXYL3fF3h52ZP+gab1eXs7GryhstL6OjRM6pLbRdvImx8pwV6GiVIZbm03ueQkIYaNXRpmtsiSrlXtV513rBSpRyXAImv2olf6YznEaqstyvnG6cmXYfJ4m9BLHHvpGlyqVzQ5aZ3CuKEh8Hq1vhbaxOj1wIGDnc/7oBDXHgs1U4CHLcra6BDS7GZ72WamUpcDYUPwvCybsnuZ3TAIv+zmXd+V+B1uXEkwCWDUH2dvxHx5Z65b118/qDXrUoF6eVaVox/BAyyjkyUgPlIq9Xm+xWBgL2xDS71lQ17389rqFXvZRLEe6iUxkW/DTT7Tj7IItZB7pYCnDK96zJjfS9xzH0XvgSpgkcLETgOgPdUTuin850p3KFzpq7ptteaJVTK1XY2o5BVM3J2pXroSQpqtbeGYrWl3LmMqQ7LcQUiNPOwzfebXw3c7R7zD3LagdhRr8X0LtsqL+XdThGxDVfVGhnpHVLgy66f8HJD/qHA==)

```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
import QtQuick3D
Page {
    background: Rectangle { color: "#848895" }
    Node {
        id: standAloneScene
        DirectionalLight { ambientColor: Qt.rgba(1.0, 1.0, 1.0, 1.0) }
        Node {
            id: node
            Side { imageSource: "Dice1.svg" }
            Side { imageSource: "Dice6.svg"; eulerRotation.y: 180 }
            Side { imageSource: "Dice3.svg"; eulerRotation.y:  90 }
            Side { imageSource: "Dice4.svg"; eulerRotation.y: -90 }
            Side { imageSource: "Dice2.svg"; eulerRotation.x:  90 }
            Side { imageSource: "Dice5.svg"; eulerRotation.x: -90 }
        }
        OrthographicCamera {
            id: cameraOrthographicFront
            lookAtNode: node
            y: 800; z: 1000
        }
    }
    View3D {
        anchors.fill: parent
        importScene: standAloneScene
        camera: cameraOrthographicFront
    }
    NumberAnimation {
        target: node
        property: "eulerRotation.y"
        loops: Animation.Infinite
        running: true
        from: 720; to: 0
        duration: 10000
    }
    NumberAnimation {
        target: node
        property: "eulerRotation.x"
        loops: Animation.Infinite
        running: true
        from: 360; to: 0
        duration: 10000
    }
}

// Side.qml
import QtQuick
import QtQuick.Controls
import QtQuick3D

Node {
    id: side
    property url imageSource: "Dice1.svg"
    Model {
        id: model
        source: "#Rectangle"
        materials: [
            DefaultMaterial {
                diffuseMap: Texture {
                    sourceItem: Image {
                        anchors.centerIn: parent
                        width: 224
                        height: 224
                        source: side.imageSource
                        sourceSize: Qt.size(width, height)
                        cache: false
                    }
                }
            }
        ]
        z: 50
    }
}

// Dice1.svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32">
<rect width="32" height="32" fill="#444"/>
<circle cx="16" cy="16" r="4" fill="#800"/>
</svg>


// Dice2.svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32">
<rect width="32" height="32" fill="#444"/>
<circle cx="24" cy="8" r="3" fill="#ccc"/>
<circle cx="8" cy="24" r="3" fill="#ccc"/>
</svg>

// Dice3.svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32">
<rect width="32" height="32" fill="#444"/>
<circle cx="24" cy="8" r="3" fill="#ccc"/>
<circle cx="16" cy="16" r="3" fill="#ccc"/>
<circle cx="8" cy="24" r="3" fill="#ccc"/>
</svg>

// Dice4.svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32">
<rect width="32" height="32" fill="#444"/>
<circle cx="8" cy="8" r="3" fill="#ccc"/>
<circle cx="24" cy="8" r="3" fill="#ccc"/>
<circle cx="8" cy="24" r="3" fill="#ccc"/>
<circle cx="24" cy="24" r="3" fill="#ccc"/>
</svg>

// Dice5.svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32">
<rect width="32" height="32" fill="#444"/>
<circle cx="8" cy="8" r="3" fill="#ccc"/>
<circle cx="24" cy="8" r="3" fill="#ccc"/>
<circle cx="16" cy="16" r="3" fill="#ccc"/>
<circle cx="8" cy="24" r="3" fill="#ccc"/>
<circle cx="24" cy="24" r="3" fill="#ccc"/>
</svg>

// Dice6.svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32">
<rect width="32" height="32" fill="#444"/>
<circle cx="8" cy="8" r="3" fill="#ccc"/>
<circle cx="8" cy="16" r="3" fill="#ccc"/>
<circle cx="8" cy="24" r="3" fill="#ccc"/>
<circle cx="24" cy="8" r="3" fill="#ccc"/>
<circle cx="24" cy="16" r="3" fill="#ccc"/>
<circle cx="24" cy="24" r="3" fill="#ccc"/>
</svg>
```