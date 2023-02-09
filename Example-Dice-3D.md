You can [Try the example online!](https://stephenquan.github.io/qmlonline/?zcode=AAAKX3ictVbdb9owEH/nr7DYQ1eppCk0LQ1CUwWaNGnt1k7ay7QHk5hg4djs4qzA1P99l4R8m0KrzQ8W+H6/+7JzdzxcKdDkQT/E3Ft2eO2vNVFSgxJR43ww7XylASN/OgTXjHrLAFQsfZc8Mk9TGQiUEU8JBS7pvhteDoc3Tpc8p/AVqBUDvcnkZCaWLuq1IJjR97bVPyPV7do5NZGeFrpKuk6h5WYmAfNbpLale+XngSWLIyfCkPxboST75jHJCtmUA4bLlaTiMw8WGmOm4YwzqSdZ6LmxC8s+I7XtdJcMg8XcqsTj2uEdHogGMFmRisFjSaIn8Yx1W/KQagacisglP1rCNA42p7HQdzschuHz+TyO2C4MvKKKu/n6WTupy8/PyVXtYKqS7Kxd0us7I7JxiWOPyDb926AWyKOBpcqDqg6rSI0d61QLh3FfGIjI6CUUz00eYZtzaTaWUBJqv0jBiCQf1La7R1WT+WZibvKtFg/yMOjBnqvYH/Xe20soR0BM/rX96hs0bLMA15mChLk2myqBvQqybcQxc3sF2dklwdmnpMV5LeVItbkrr/fEzCh/fQG9UAHQ1YJ7ExoyoIYq6KWCKvQjYFOq4YRSy1udlFFD1URHhnZ26xe2bTf8yPbvnD0NphXrVHoLBZE150K4ZEWBVUxmvTBtBft7Q+b3y/5nxu/jcMbgVnKs09hLKl5oCgHTjZjypoaJZbFg8Kh0yrM2ZeXHhKyw2hc6rU9yziXXpRaIpeQycImGuDydgwpdcp28XK1cUibLjyFVlOXQ/g/er/+V94OrI71/7nTwQ8THa/0KRWPAac871eZbzBWRBnQjfeRd08SBpQ8nlVRSadIbwaXPIGMYm/Ohhuztkp+14MijgqXDxm8cRxQM/HyOsp10vMkGm0a+sSqT8XhMTtYn5AO5sUmescarKnCbF3HbAret4J7/AsrMksI=)

```qml
import QtQuick
import QtQuick.Controls
import QtQuick3D
Page {
    background: Rectangle { color: "#848895" }
    property color blk: Qt.rgba(0.2, 0.2, 0.2, 0.75)
    property color wht: Qt.rgba(0.7, 0.7, 0.7, 0.75)
    property color red: Qt.rgba(0.7, 0.2, 0.2, 0.75)
    Node {
        id: standAloneScene
        DirectionalLight { ambientColor: Qt.rgba(1.0, 1.0, 1.0, 1.0) }
        Node {
            id: node
            Model {
                source: "#Cube"
                materials: [
                    DefaultMaterial { diffuseColor: blk }
                ]
            }
            // 6
            Dot { x: -25; y: 50; z: -25 }
            Dot { x: 25; y: 50; z: -25 }
            Dot { x: -25; y: 50 }
            Dot { x: 25; y: 50 }
            Dot { x: -25; y: 50; z: 25 }
            Dot { x: 25; y: 50; z: 25 }
            // 1
            Dot { y: -50; c: red }
            // 4
            Dot { x: 50; y: -20; z: -25; r: "z"; c: red }
            Dot { x: 50; y: 20; z: -25; r: "z"; c: red }
            Dot { x: 50; y: -20; z: 25; r: "z"; c: red }
            Dot { x: 50; y: 20; z: 25; r: "z"; c: red }
            // 3
            Dot { x: -50; y: -20; z: -25; r: "z" }
            Dot { x: -50; r: "z" }
            Dot { x: -50; y: 20; z: 25; r: "z" }
            // 2
            Dot { z: 50; x: 20; r: "x" }
            Dot { z: 50; x: -20; r: "x"  }
            // 5
            Dot { z: -50; x: -25; y: -25; r: "x"  }
            Dot { z: -50; x: 25; y: -25; r: "x"  }
            Dot { z: -50; r: "x"  }
            Dot { z: -50; x: -25; y: 25; r: "x"  }
            Dot { z: -50; x: 25; y: 25; r: "x"  }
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

// Dot.qml
import QtQuick
import QtQuick3D
Model {
    property string r: ""
    property color c: wht
    source: "#Cylinder"
    materials: [
        DefaultMaterial { diffuseColor: c }
    ]
    scale: Qt.vector3d(0.2, 0.05, 0.2)
    eulerRotation.x: r === 'x' ? 90 : 0
    eulerRotation.y: r === 'y' ? 90 : 0
    eulerRotation.z: r === 'z' ? 90 : 0
}
```