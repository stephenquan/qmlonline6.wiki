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
            Model {
                source: "EsriText.mesh"
                //source: "#Cube"
                materials: [
                    DefaultMaterial { diffuseColor: Qt.rgba(0.053, 0.130, 0.219, 0.75) }
                ]
            }
        }
        OrthographicCamera {
            id: cameraOrthographicFront
            lookAtNode: node
            y: 400; z: 1000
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
}

// EsriText.mesh : https://www.arcgis.com/sharing/rest/content/items/a9e31e8cf9c34013a9a2d6fef0a7285b/data
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAES3icfVJNj9MwEL33V1jdC0ir2Gla2oZT1YKEtAt0QVwQB8eZJFYduxrbKgva/75u+pEmLczBTmbefD0/WW8NOrJ2ay/FZiA7v9HSaIdG2b7/gT8b7/ruZDX4yksgfwckWMbFpkTjdZ6SJxCO61KFGBFGGUzJ8G42ns3mkyF5aeCfTX7K3JsMWTbk5AtlNHwToOEcW0kM9aTRXD3IsnKhKK8zCdotD7XXLsIy42/iiN2TzvH22O1Gx1NXHdwd52NwqB5wb9Z4FBA2+WBRfoffLqrBVsMrHKVn5N3SZ3CNqLkDlFzZlPy8CjYbQ8G9co9HXFg4l0XhLfQWZhGbJPeERXHC9tconu+v6eRy75P96njaePv1BV1lSuTbSoolrwH5Db5EE7iEfsQgmw5OGbNZuD3hN/h9TsmYsffkT0pixlhvjsP5Q8IuWV1051pUBm1USKVSsuUIFy0PsmxE828VHeb+//xHafo6A1xoGd4pqO5iCsexBNfbaYtmC+jCWkPwCvDJuCYvem5fPhCyDa99rhl90oXU0rVV0GstdZkSh771FmjqlExHgS5nUtKSlXtsCh04ZMfpXwYDSklHnyQllXOhOaW73S7iKEppI2FqaiuOoSNFsI6KQEGglIaRakv5HJIYZqKYi2TM4oTP+Sh/V0DB+HQ0m2Q0546/AoDkL6g=)