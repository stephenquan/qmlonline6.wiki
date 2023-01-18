```qml
import QtQuick
import QtQuick.Controls
Page {
    ScrollView {
        id: scrollView
        width: parent.width / 2
        height: parent.height
        ScrollBar.vertical.width: 20
        ScrollBar.vertical.policy: ScrollBar.AlwaysOn
        TextEdit {
            id: textEdit
            width: scrollView.width - 20
            text: `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 16 16">
<path stroke="orange" stroke-width="1" fill="none" d="
M 8 2
L 14 14
L 2 14
z
"/>
</svg>`
            wrapMode: Text.WrapAtWordBoundaryOrAnywhere
            font.family: "DejaVu Sans Mono"
            font.pointSize: 10
        }
    }
    Frame {
        x: parent.width - width - 10
        anchors.verticalCenter: parent.verticalCenter
        background: Rectangle {
            border.color: "#8c8"
            border.width: 2
            color: "transparent"
        }
        padding: 2
        Image {
            id: scratch
            source: `data:image/svg+xml,` + textEdit.text
            smooth: false
        }
    }
    
    Frame {
        x: parent.width * 3 / 4 - width / 2
        anchors.verticalCenter: parent.verticalCenter
        background: Rectangle {
            border.color: "#8c8"
            border.width: 2
            color: "transparent"
        }
        padding: 2
        Item {
            implicitWidth: scratch.width * 20
            implicitHeight: scratch.height * 20
            Image {
                anchors.fill: parent
                source: `data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20">
<rect x="0" y="0" width="20" height="20" fill="white"/>
<rect x="10" y="0" width="10" height="10" fill="#eee"/>
<rect x="0" y="10" width="10" height="10" fill="#eee"/>
</svg>`
                fillMode: Image.Tile
            }
            Image {
                id: preview
                anchors.fill: parent
                source: `data:image/svg+xml,` + textEdit.text
                sourceSize: Qt.size(width, height)
            }
        }
    }
}
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAH9Hic3VXfb5swEH7nr7Dcl21tIaTVFKFSqek2bVKrrkvVvsYFB7wYGxknJJ36v+/MDwdoVlXTnmYhwL77bO67uw+W5VJpdKtvVyxaOqw3dS+l0ErywvlOEop+OQjGLIIVfs9o2SyYweIAFdZgl0sW6zRAOVFUaLeaIQ+NrT2lLEm1dain1lqfNCXKXVOlWUS422w4Hr3mlEvOom3QMV3wkmyLG2FRd3SjP8dMd0Jow9CNqWdozt2F2ARz3P0UMww6QPOzYp2gTcZFEeJU6zzwvLIE0IkrVeKNR6ORBx4YrWGrqdyEeIRGyP8IFz53znICWxfA/JKGWCoiEoqb+XF1boh9jBaM8xALKcAYh9i5RhOg9gr5p3DBc2weTw72YEdz2vm8H5Ii+bWMaVCR4T7A9EI/SBVP5UrERG1v1IXYlilVtIdbQE24C5IxDhTjT/QnuV+hGREFupZC4pe+uWRCz9gTnOTvyHp2dvcvimS0k4rNoGSOUfvsbEBElEpV2LRfgj9VFtlftqhHEi0TZSIM0A8aaeCW00EVPAIJVLmR5BL2wweTaIL3ObTF2LO1KA1pK+pvwYOgzchJHDORdNHfsl2TtaPpK6KjtLdeyJWKgNB5TDQJmEGaFB9CyR3N0aEtYte89JGZlOarF4QXdG823pSSD+gEOvnUpqbb1f9fZjTNhonJchAZph+sMJgcWXIGqtB6f230rnWvBe+l/75S6DJrWr/l84XTa7XxV7o0NpfRJQVpQWYRo211b8QIrI2U1++1MpUp07RSnxbnD4F+B+hb4AGlfVwN89+M26N2ZhivWvEqft07xvvS9vymJJiezBVdd390/yxBrzfvDl3r6a12C3h5V9Fy1FDy/g8xtT3+/Bv6fi7c)