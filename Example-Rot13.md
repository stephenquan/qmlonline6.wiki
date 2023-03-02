You can [Try this Example Online!](https://stephenquan.github.io/qmlonline/?zcode=AAADx3icpVHbTgIxEH3nK8Z9gkTW2xtGE0C8K6AoXsJD3XahurR1mMIuxn+3K0QtGBN1Hpo9M3POzJyVQ6ORoE1tK6OngvRgWNeKUCejxfwpy7SlUaHF+gJeCuCirhM7VLPCPJVHWoGN9Q+UeWgiOQ0qYBgKReE7gjJsfjYcoLamptMvennMhoSxTJLuTILQCq+FJCWiAsGRMpYCr9QRKTW4pAXRPCSvgFRmKf/Noss9yMyZ5m5oPiDsOlilrkZe01ZxhlkTqyqbDASKJS45hlu2MxDwnPsLD6gnCmJ3+aMdGsFBjwUCuXrCphlw3V/xj3otLH/9372mpd/Y90ub/uoTatrYKrr/FOa49KMPsze2KiKp1ZxKjvVlfRRkUYHLhihMwiJRXLtn5WlvrS9XIYKd3YVFgvNmq31x2bm67t7c3lVr9b3G/sHh0fHJ6ZnS5hlHZMeTNJuyh4iLuD+Qj0/J0HfxHgKP5yl6PE8xCKXiIm3GxagEPShtz498fQOy+Arr)

```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
Page {
    ColumnLayout {
        x: 10
        y: 10
        width: parent.width - 20
        GroupBox {
            Layout.fillWidth: true
            title: "Input"
            TextEdit {
                id: inp
                width: parent.width
                wrapMode: Text.WrapAtWordBoundaryOrAnywhere
                text: "The quick brown fox jumped over the lazy dog!"
            }
        }
        GroupBox {
            Layout.fillWidth: true
            title: "Output"
            TextEdit {
                width: parent.width
                wrapMode: TText.WrapAtWordBoundaryOrAnywhere
                text: rot13(inp.text)
            }
        }
    }
    function rot13(txt) {
        return txt.replace(/[a-z]/gi, c =>
              "NOPQRSTUVWXYZABCDEFGHIJKLMnopqrstuvwxyzabcdefghijklm"
            [ "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz".indexOf(c) ] );
    }
}
```