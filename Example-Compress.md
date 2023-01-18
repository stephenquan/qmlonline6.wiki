```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
import qmlonline
Page {
    id: page
    ScrollView {
        id: scrollView
        anchors.fill: parent
        ScrollBar.vertical.policy: ScrollBar.AlwaysOn
        ScrollBar.vertical.width: 20
        ColumnLayout {
            width: scrollView.width - 20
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
                    Item {
                        Layout.preferredHeight: page.height / 2
                    }
                }
            }
        }
    }
}
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAKQnic7VbBctowEL3zFSqn9lCHcGo904NxSePGHZICptObagtbQZaEJIeIDv9eCQeHGEPpNEx7yJ68u2+lfburHeOcM6HAjbopcDxr4Seq4zOqBCOybg+hZoWqzPOcMEowRa1rmCLwswWM4MQF3KhrZRibY0iE0eLBu0HIylGZIY0zJqQzxYTYIwSiqnKWB/WgcO6QUDiGxOGM4Fi7Wy6PLKCWA3ooaoETlbmg26lAPiNFTktqW1laeQA/JluGg7fb8VYkhzGmqVu3fxKs4D12XzvXSnnhmu2kvEaJAu3AFFYEuaDts5wLJGV7B3Eg/xqPsqYlh0bcPhpH0PlDWnV6AeWF2uW2kRG6V/0E7+O3ETtZmPKDmGNrUeEF5F9YYpK0STgTo3pqwkTSYwVNoNAD4VG9yJDYz3LN1EQboqMMgbl9TOCHYAsKpqaat0XOUQKYGVKgjJ/ApQYJS1/tL8iq0dNsPV3XBoV6jrb925YMtVQod6QSZvQ3z+y1GSPH+t/8dQueWlYn2g9jGr9siKM3RPc/nse2ZyT8hmP/HQmiYSqX4+UgmqVzjc+ux53bUJx/DK5kRw3751+1/z4Mo4B5saCfL75HV/PRjGvpe5d3s/5F/8PLBmnGn26DPD5Eu0O6z7RErATmkt93wFw9RUKg5BLhNFPlz5iTrRVwBpon//itVX6tWqtf411wXw==)