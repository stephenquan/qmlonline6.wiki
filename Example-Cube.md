```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
import QtQuick3D
Page {
    id: page
    background: Rectangle { color: "#848895" }
    property color red: Qt.rgba(0.553, 0.030, 0.019, 1.00)
    property color orange: Qt.rgba(0.553, 0.330, 0.019, 1.00)
    property color green: Qt.rgba(0.053, 0.530, 0.019, 1.00)
    property color blue: Qt.rgba(0.053, 0.030, 0.519, 1.00)
    property color white: Qt.rgba(0.553, 0.530, 0.519, 1.00)
    property color yellow: Qt.rgba(0.553, 0.530, 0.019, 1.00)
    Node {
        id: standAloneScene
        DirectionalLight { ambientColor: Qt.rgba(1.0, 1.0, 1.0, 1.0) }
        Node {
            id: nodec
            Node {
                id: nodeb
                Piece { x: -110; y: -110; z: -110; bottomColor: red; leftColor: green; backColor: yellow }
                Piece { x: 0;    y: -110; z: -110; bottomColor: red; backColor: yellow }
                Piece { x: 110;  y: -110; z: -110; bottomColor: red; rightColor: blue; backColor: yellow }
                Piece { x: -110; y:    0; z: -110; bottomColor: red; leftColor: green }
                Piece { x: 0;    y:    0; z: -110; bottomColor: red }
                Piece { x: 110;  y:    0; z: -110; bottomColor: red; rightColor: blue }
                Piece { x: -110; y:  110; z: -110; bottomColor: red; leftColor: green; frontColor: white }
                Piece { x: 0;    y:  110; z: -110; bottomColor: red; frontColor: white }
                Piece { x: 110;  y:  110; z: -110; bottomColor: red; rightColor: blue; frontColor: white }
            }
            Node {
                id: nodet
                Piece { x: -110; y: -110; z: 110; topColor: orange; leftColor: green; backColor: yellow }
                Piece { x: 0;    y: -110; z: 110; topColor: orange; backColor: yellow }
                Piece { x: 110;  y: -110; z: 110; topColor: orange; rightColor: blue; backColor: yellow }
                Piece { x: -110; y:    0; z: 110; topColor: orange; leftColor: green }
                Piece { x: 0;    y:    0; z: 110; topColor: orange }
                Piece { x: 110;  y:    0; z: 110; topColor: orange; rightColor: blue }
                Piece { x: -110; y:  110; z: 110; topColor: orange; leftColor: green; frontColor: white }
                Piece { x: 0;    y:  110; z: 110; topColor: orange; frontColor: white }
                Piece { x: 110;  y:  110; z: 110; topColor: orange; rightColor: blue; frontColor: white }
            }
            Node {
                id: nodem
                Piece { x: -110; y: -110; z: 0; leftColor: green; backColor: yellow }
                Piece { x: 0;    y: -110; z: 0; backColor: yellow }
                Piece { x: 110;  y: -110; z: 0; rightColor: blue; backColor: yellow }
                Piece { x: -110; y:    0; z: 0; leftColor: green }
                Piece { x: 0;    y:    0; z: 0 }
                Piece { x: 110;  y:    0; z: 0; rightColor: blue }
                Piece { x: -110; y:  110; z: 0; leftColor: green; frontColor: white }
                Piece { x: 0;    y:  110; z: 0; frontColor: white }
                Piece { x: 110;  y:  110; z: 0; rightColor: blue; frontColor: white }
            }
        }
        OrthographicCamera {
            id: cameraOrthographicFront
            property double sc: Math.min(page.width / 1000.0, page.height / 1000.0)
            horizontalMagnification: sc
            verticalMagnification: sc
            //eulerRotation { x: -45; y: 45 }
            eulerRotation { x: 70; y: -35; z: -35 }
            //x: 2500; y: 3600; z: 2500
            x: -100; y: -460; z: 100
        }
    }
    View3D {
        anchors.fill: parent
        importScene: standAloneScene
        camera: cameraOrthographicFront
    }
    ParallelAnimation {
        running: true
        loops: Animation.Infinite
        NumberAnimation {
            target: nodet
            property: "eulerRotation.z"
            from: 720; to: 0
            duration: 30000
        }
        NumberAnimation {
            target: nodec
            property: "eulerRotation.x"
            from: 720; to: 0
            duration: 30000
        }
        NumberAnimation {
            target: nodec
            property: "eulerRotation.y"
            from: 720; to: 0
            duration: 30000
        }
    }
}

//Piece.qml
import QtQuick
import QtQuick.Controls
import QtQuick3D
Node {
    property int spacing: 5
    property color topColor: Qt.rgba(0.253, 0.230, 0.219, 1.00)
    property color bottomColor: Qt.rgba(0.253, 0.230, 0.219, 1.00)
    property color frontColor: Qt.rgba(0.253, 0.230, 0.219, 1.00)
    property color backColor: Qt.rgba(0.253, 0.230, 0.219, 1.00)
    property color leftColor: Qt.rgba(0.253, 0.230, 0.219, 1.00)
    property color rightColor: Qt.rgba(0.253, 0.230, 0.219, 1.00)
    Model {
        source: "#Cube"
        materials: [ DefaultMaterial {
            diffuseColor: frontColor
        } ]
        y: spacing
    }
    Model {
        source: "#Cube"
        materials: [ DefaultMaterial {
            diffuseColor: backColor
        } ]
        y: -spacing
    }
    Model {
        source: "#Cube"
        materials: [ DefaultMaterial {
            diffuseColor: leftColor
        } ]
        x: -spacing
    }
    Model {
        source: "#Cube"
        materials: [ DefaultMaterial {
            diffuseColor: rightColor
        } ]
        x: spacing
    }
    Model {
        source: "#Cube"
        materials: [ DefaultMaterial {
            diffuseColor: topColor
        } ]
        z: spacing
    }
    Model {
        source: "#Cube"
        materials: [ DefaultMaterial {
            diffuseColor: bottomColor
        } ]
        z: -spacing
    }
}
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAWTHiczVhbb9owFH7nV1jdSyu1wZCma+lTBZo0qWxtJ+1l2oMTTLDq2Mw4ozDx3+c498wUpwWxPEBin1vO9x3bJySacyHBo3yMSfDcIbVHZ8iZFJwumuP3aMVj2Rx2R50HFGLwpwPURSYDMFeP+sFHwXMoeMzU4BMOJGIhVYIg4JSLATj5cH15fX3jnYCNFp8LPsdCrtJ5ILBSe5SOCH10Ch3Pc88BdKAL9V/v5hz0HAjPTKpcKFfYoO3aaIcCY1ZVhqmyZ6Ps0xgbdLOwvVd1lzMiTVF7NsorTClfbtduhP2FT3LMctwWCqDJHeUMfwsww8XciAgFHuEM0XsSzqRCEEU+wUwOUyBzl8q6dlH+nGXQGjzmXpkaDmqjBsGqsP/PzAPBQcKrlwG46PXgLVjlN+v8xudS8iiLVzHrFlA8zePXgN9qumYjaTIrwRtcKavqsnHV0rC2YmVYJHBkAwnxWrsq0qWudumyzM0Ou5aJ2BldMxG2b92eJFPBC97rerVNxC5XLQ2XuWlPkl2uNm3KUbYrR/0v+Txzn67UB6nGLZ7eXYxb7B6gFi1z1bYUjWbbVqJlFtoWojU93l2HWzy9uwyt6bHXKozaVSE8SMXBPVQXPEglGd63bdXAthVieJO21WCE6d3Mh3tguREme0aXd1+FnPFQoPmMBEMUYYEMZ8RAT1RFPyWuanLFcXjCY1+1GYtgAMZIzpyIsNOkJXGWZCJnoAt6EMLkfKoHZ1gfafPRs5rNGRdkrRwhOkYhI1MSoOQcrI7K9RPrb+VYze2Q6nZxTLF44lLPZ6BfehrzS6+RLIPsx6yKXS/d8N2mTrerpPoeTOXcK5iClYzU5DTZMqmLy6ts4aoIpWbT3+8EL91RBRXEApWYhTMllCbdnsAVKNLmUDcQ2zuKFM/XcU2dPyCBKMX0jpEoy0RhRcSMERYOgBRxaZtyPl8MQKHgfGZTwhQZy0YkjnwsTBaTSyIRYmk62+QMU51rDRxnfVKTU2UQKbD6eh9QpVKbnMQiY4erCNfMeLvwArvwXv7v8FZ7C2/T2XQ63a5euJxfEW18qbD8zuGOOpXNtlhWCJNgMUeBZpxn6sDLTb/swftpD95Pe/D+658Oqkf3t5morsBvDKLcat9moLJhvc1AdV+xtDBWeNEKExc8FgFOvjANYx+X/FKUxYIgqtaHH2CEpyimcpyNNYg8IdNpvMBZHGVeS8qBn8W9InVGjcrSdfCgCqi2xXRxhKAK+I1BvRwnqJJS26I6QlD5cmEMaX0cRpUr0LaoGvBtOn8BMBr7zQ==)