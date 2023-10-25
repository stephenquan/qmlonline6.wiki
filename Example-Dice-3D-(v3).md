You can [Try this example online!](https://stephenquan.github.io/qmlonline/?zcode=AAAQJXic3VZdT9swFH3vr7DCS5FYGpq0C4EiMSokpHUbMO1l2oPruolFYneOQwsT/33X+WoSWhamTohF4Cb28cm95344LFoIqdCVukoYue2w2qN5LriSIowb8/a48wX7FP3qILjYzEMLeEwfppjc+lIkHCavKVGY+yEAERGhkB4y9lzHdY8GBnpM4Z/ErKApqGLYMzsLBac3hHJaro2ZBD4mOA4/Mj9QQIqjKaNcnWfcV8qU/hR3D03rANWG/fxtG95YvJXDdG3yAhNtN4vAsxuRSELB+jEj9NCM73yjwvgsepiijxFNQiqvhcLaA/PeQ4eu1ZbD3sZx1JrC2Ubxrj1HfyPH6iVmDLZR1M1Y332WKhC+xIuAkXMcUYk3xI6kC1XohYTEreFCIW7PlA7+hliDDq5lHaMHCItlWbW1hRQLKtU9molkCqkcEw/ZltWbYBWYEV51sxvGu7oGzCWbqeAgrQczoDpP9yEF92uUMcEhTfP1DjJaSHvWjckB0v8VZCZCNn5jdGmPK65jTgIhY3POwlBXn6QVf7NiTatnezlloj0vXl6jSTSl8oxDOHW4KlYoLH2qGoIWgkHIG9lmlBiIxiL2UMlpXvI540ytWWTCOeO+h5RM1rNzKSIPve9DrJTw0DpSs0SmRGls8gju1vrVrqy3hy2tf+x0er20lsyfUdhowe07daXhlbkcKwnmNQo0c3AC8LCiUlws75XtfK0E+E8lwyGo8b2W4mM6x0moJvl6o2hTn9l8nsR0ghce+kpXKpHNtly34FJREE+PW2D6KsoCMh1efMmflEbzSsvVQ/2+sxWSVfHzmMtofRz+ybaNJbvpKpSvRKkF/oY9ZL0lhptu3o7yTrR1++PWFR2alo7BwB4gDXF4nspfOPlkoRXbVCilyyXnyB5fsHMC1c24bujPblLgX3uJi6+YZQDVbrxQzqez9Zn104/yDk6kQb0flJ8gnRMY0CoKeTwyAqUWXq+3XC7NpW0K6ff60Eh66ZfKHRweH8RqZFjIQnYf/ozTzon+mMrSf2TATJ4i2b1O0ZGx5ziO0QMoYZLAyUeA4nBoIHKf/cqR4ZRYOD9TrH7laWlo/9UM7TuZoW5qp11CCSFNqJsh9Y6N0LpL9ltwqRGmHbrvvJr7bmvvdxj7DawthRr8X0LtMqP+XtThGxDV/adCvSCqbSxop/9v315X4A==)

```qml
import QtQuick
import QtQuick.Controls
import QtQuick3D
Page {
    id: page
    background: Rectangle { color: "#848895" }
    Node {
        id: standAloneScene
        DirectionalLight { ambientColor: Qt.rgba(1.0, 1.0, 1.0, 1.0) }
        Node {
            id: node
            Face { imageSource: "Dice1.svg" }
            Face { imageSource: "Dice6.svg"; eulerRotation.y: 180 }
            Face { imageSource: "Dice3.svg"; eulerRotation.y: 90 }
            Face { imageSource: "Dice4.svg"; eulerRotation.y: -90 }
            Face { imageSource: "Dice2.svg"; eulerRotation.x: 90 }
            Face { imageSource: "Dice5.svg"; eulerRotation.x: -90 }
        }
        OrthographicCamera {
            id: cameraOrthographicFront
            lookAtNode: node
            y: 800; z: 1000
            property double sc: 300/Math.max(Math.min(page.width, page.height), 1)
            scale: Qt.vector3d(sc, sc, 1)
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
        duration: 30000
    }
    NumberAnimation {
        target: node
        property: "eulerRotation.x"
        loops: Animation.Infinite
        running: true
        from: 360; to: 0
        duration: 30000
    }
}

// Face.qml
import QtQuick
import QtQuick.Controls
import QtQuick3D
Node {
    property string imageSource: ""
    Model {
        source: "#Rectangle"
        materials: [
            DefaultMaterial {
                diffuseMap: Texture {
                    sourceItem: Item {
                        anchors.centerIn: parent
                        width: 224
                        height: 224
                        Image {
                            anchors.fill: parent
                            source: imageSource
                            sourceSize: Qt.size(width, height)
                        }
                        Text {
                            anchors.horizontalCenter: parent.horizontalCenter
                            anchors.bottom: parent.bottom
                            anchors.bottomMargin: 10
                            text: imageSource
                            color: "white"
                        }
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