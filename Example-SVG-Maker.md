You can [Try the Example Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAJkXic3VZRT9swEH7vrziZl21AmqQVqiKKBGzTJoEYA8FrjeM2Hk4cOS5tmfjvsxPbTUqH0NSnWVFtn+/z+bvzncvyUkgF1+p6zshjj3WmwbkolBS86v3AMwq/e6DbDdESfsfowgpMY2kClV/w4gVLVZZAiSUtVFDPoA+xX88om2XKKzRTv9pYOsMyeKJSMYJ5YDeMw7eUSsEZWSWtpVO+wKvqqvCoW7pUX1KmWhQcDWWXOgvW7pqiJXPYPoppBp3A5Lh6msEy50U1RplSZdLvLxYaNAiEnPXjMAz7WgPBk97qTCzHKIQQBrH+0EnvmDBJOAWi5dERArJqejlGIwSVjsgjHaMHjsmjmx7WxxmjGMGUcT5GhSgogr7erMT6nA6kJC6qxtub0MhB7cbpGF1CdARRDBcQDSEKm76ejlynpc87sBOHxtQFxLExcQGDcN2PrHykLe2CUBxaBpbCwBJzvZY/ww4sxQ2lyFHw3dBKh5aQuQonk+59k7i8FClN6psa3OvpqboXMj0T8yLFcnUlT4vVIqOSdnBTnbDBFOeM6/uPPtNf+G4ON/rgcCkKgV7rloIV6oY9a0vR+ia/9Na/XyXOaStPlhv5fAiub22AC5IJWfmcPNf6VHpkV+xRD9p7M2kYJvCTEoWLGacbKfqgnUBlQAQXej+0NyIjtE3BVYrOmkO1Y7lB2rQSpykrZm3093xdAV2zRQ8rknXklZhLoh06SbHCCTNIE+J9XQ8OJrDvK0xgBl1kLoQ59RTzim6NxrtC8gkGuswOfWjaJff/i4yi+WZg8lK/AEzd+6ptYuSdE4Vbtb/Zx8ipN6/Ra/1tV6HtWVMKnD9fKb11N/7p0YjNZx4NqcMCRohgVf+6J0EPGyrNuKlUi4wpWlcfh4s2gVELGHngHqVdXAOL3o3bUu1MM1pNxav9G9wy3i1tL+8KgsnJUtKn9r+QnQXo7eRdo5t6eq2CSg8+1G45sC75+BdOLsdf/gAyeKL4)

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
            text: `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32">
<circle cx="16" cy="16" r="8" stroke="black" stroke-width="2" fill="none" />
<path stroke="transparent" stroke-width="1" fill="black" d="M 16 12 L 14 10 L 14 2 L 18 2 L 18 10 z" />
<path stroke="transparent" stroke-width="1" fill="black" d="M 20 16 L 22 14 L 30 14 L 30 18 L 22 18 z"/>
<path stroke="transparent" stroke-width="1" fill="black" d="M 16 20 L 18 22 L 18 30 L 14 30 L 14 22 z "/>
<path stroke="transparent" stroke-width="1" fill="black" d="M 12 16 L 10 18 L 2 18 L 2 14 L 10 14 z"/>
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
            implicitWidth: scratch.width * 10
            implicitHeight: scratch.height * 10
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

