You can [Try this example online!](https://stephenquan.github.io/qmlonline/?zcode=AAAR6Xic3Vbbbts4EH33VxDqiwu4siwpWUWtC2RjLBCg2d2kRV+CPNA0LRGRSIGiYieL/PsOdY1l2VYuRdEOEpoiD4fDwxnOsDgRUqFLdZkxcjtgG5/mmeBKiihtj3/B9yJT7WFnNvgXBxT9N0AgbOGjBD7zjzkmt4EUGYfBK0oU5kEEQEREJKSPjHee63knRwZ6zOF/i0WlplKVwprFaSQ4/Uoop/XcjEnQxwTH0RcWhAqU4njOKFdnhe5LZcpgjocT0xqhjeZ9uVvHjtWuHIY3Bq9oQrGi0pm10FpiQEc+ut6a0HJtzBihEzO9C4wRAgssdDPagzxukBPvANZpsCcHoG4D/XAIa5fYk8PWHpXQDzuxN1sjQBYNgEy/i/1KaBZReSUU1ndsrv2C5BlW+HqyrXJ7xf3TFXb3igsN2LG/llRkklDtprXvGjvBsXYPhqN0lyNUMqNLnEXqosTv2b+SBVsus5Re4MRH3+haZXIXa90nOFc09pFuey7TgjkJhUxNiDow9JzrqJbQ761gxRYq9JFtu72XhFSH8vPWnMfN29NXqrMtWRQ9+1xaKs9oXMzqdrH9Cr6yB5q/VCl0hjlho5KE973VPfZGat95IVPQsAfICjg6y/2hYm1r4kXa50IpEdc6i89XaLrAMmDgsRPrWUoU8POKO62S2ipkas9D0ZZ+93cYtR+xe3b3IR98dNTN4La2zZHmq+n9I1UoAomTkJEzHFOJOxIvySeeQv+SohWckRC3p0rnjo5EDe++Z1kfte0Ty9q0PpEioVLdo4XI5lCHpMRHjmWN4SkOzRivh0WH8aEuYMwyHvN+GZSQkzcDMyU4KkL4DlKEkM5imJIR0v9PkAUJRfud0dVGFbH3MSoqrbz02V0LFaTtJ68ssLJ4TuUpZ3GeJZ9YoSBkqGoRWhEGTt3Kro17w20kkPNqneY5XzIOEVAjZMY544GPlMya0aXUEf+HDXelhI+am1pkMldUXKD1A6xfv5X1znFP6x8Hg/EY1YXg4BM0aB1HPJ0aoVKJPx6vVitz5ZhCBmMbFo51XYXuwFn+FOupYUFx5djwZ3wefNKVb5FepwaMlBmj6GsvmhrvXNc1xgAlTBLwdAIqJscGIvfFr5wabo2FeMmxesvPtaH2TzPUdgtDvdxOp4YSQtpQr0DqFZ3QzSM5v8KRWtf0hsd3f9rxvd6nf8O779Dak6ij34uot/Sol5N6/AuQ6v1Qop5xq30s6Mf//wB+ZY8=)

```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
import QtQuick3D
Page {
    id: page
    background: Rectangle { color: "#848895" }
    Node {
        id: standAloneScene
        DirectionalLight { ambientColor: Qt.rgba(1.0, 1.0, 1.0, 1.0) }
        Node {
            id: node
            Repeater3D {
                model: [
                    ["Dice1.svg", 0, 0 ],
                    ["Dice6.svg", 0, 180 ],
                    ["Dice3.svg", 0, 90 ],
                    ["Dice4.svg", 0, -90 ],
                    ["Dice2.svg", 90, 0 ],
                    ["Dice5.svg", -90, 0 ],
                ]
                delegate: Node {
                    eulerRotation.x: modelData[1]
                    eulerRotation.y: modelData[2]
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
                                            source: modelData[0]
                                            sourceSize: Qt.size(width, height)
                                        }
                                        Text {
                                            anchors.horizontalCenter: parent.horizontalCenter
                                            anchors.bottom: parent.bottom
                                            anchors.bottomMargin: 10
                                            text: modelData[0]
                                            color: "white"
                                        }
                                    }
                                }
                            }
                        ]
                        z: 50
                    }
                }
            }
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