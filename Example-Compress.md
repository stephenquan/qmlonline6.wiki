```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
import qmlonline
Page {
    ColumnLayout {
        x: 10
        y: 10
        width: parent.width - 20
        spacing: 20
        GroupBox {
            Layout.fillWidth: true
            title: "Compress"
            ColumnLayout {
                width: parent.width
                spacing: 20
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
                        wrapMode: Text.WrapAtWordBoundaryOrAnywhere
                        text: System.stringCompress(inp.text)
                    }
                }
            }
        }
        GroupBox {
            Layout.fillWidth: true
            title: "Uncompress"
            ColumnLayout {
                width: parent.width
                spacing: 20
                GroupBox {
                    Layout.fillWidth: true
                    title: "Input"
                    TextEdit {
                        id: inp2
                        width: parent.width
                        wrapMode: Text.WrapAtWordBoundaryOrAnywhere
                        text: "AAAALXicC8lIVSgszUzOVkgqyi/PU0jLr1DIKs0tSE1RyC9LLVIoAcrnJFZVKqTkpysCAHvkEFE="
                    }
                }
                GroupBox {
                    Layout.fillWidth: true
                    title: "Output"
                    TextEdit {
                        width: parent.width
                        wrapMode: Text.WrapAtWordBoundaryOrAnywhere
                        text: System.stringUncompress(inp2.text)
                    }
                }
            }
        }
    }
}
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAITnic7VNNU8IwEL3zKyInPViBk3bGQ62oaB1UvhxvtQ0lkiYh2QjB4b+bioJI/WZGD+zt7b529232kVRwCegSLjWJ+gWyAB2fM5Ccqrf5IDRcwyw9SClnlDBcuAgTjB4KyIbPqU7ZlPmcymLkonJphswCGpIYei4SocQMnCeEtlFlTlAijAhL3Ne5Y8m1OOCjVz2ymDZ2uoTSzvS3IDVeoAABil1U9HkqJFaquFB9Z/4PZl3i5I37ydjfGP+tjBoTGoq5lCYeQTUmeTpegsQuIky8W/+K3hlXhuKcx3aorLHTsdCDDpfxAdcsDqWpS4+ZYQ/LfEVPquyXVlSzh9Eguzl0K/mQoa7d2J1OBY4Rv8cSga3TcGxQzJONfPGTpexyZvWvUdfwm+f4m3U3jAKcOgqkPdsXW2zas3Cy+taP1jtHkxV6tsWitWtnrq38szsqejaCaxL5u7TWbiRq3BrX2/1kYMjORat0F8jyYe1MlaBRLV8Zfy8I2jXuRZKdHt20zwbNvjDK907u+9Wj6v7a1at09dw4ma8rKzT2pDB5BNMaB7Q=)