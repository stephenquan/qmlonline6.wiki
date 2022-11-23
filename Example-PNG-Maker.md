```qml
import QtQuick 2.15
import QtQuick.Controls 2.15
import QtQuick.Layouts 1.15
import qmlonline
Page {
    
    property var rows: textEdit.text.split(/\n/).filter(r => r.length)
    property int cols: Math.max(...rows.map(r => r.length))
        Frame {
            TextEdit {
                id: textEdit
                text:
`.....pppp.....
...pppppppp...
..pppppppppp..
.pppwwppppwwp.
.ppwwwwppwwww.
.ppwwbbppwwbb.
pppwwbbppwwbbp
ppppwwppppwwpp
pppppppppppppp
pppppppppppppp
pppppppppppppp
pppppppppppppp
pppppppppppppp
pppp.pppp.pppp
.pp...pp...pp.
`
                font.family: "DejaVu Sans Mono"
                onTextChanged: Qt.callLater(grab)
            }
        }
        Frame {
            x: 0
            anchors.bottom: parent.bottom
            Item {
                id: scratch
                implicitWidth: cols
                implicitHeight: rows.length
                Repeater {
                    model: rows
                    Repeater {
                        property int rowIndex: index
                        property var rowData: modelData
                        model: cols
                        Rectangle {
                            x: index
                            y: rowIndex
                            width: 1
                            height: 1
                            color: getColor(rowData[index])
                        }
                    }
                }
            }
        }

    Frame {
        x: parent.width / 2
        background: Rectangle {
            color: "#89a"
        }
        Item {
            implicitWidth: (cols || 1) * 20
            implicitHeight: (rows.length || 1) * 20
            Image {
                anchors.fill: parent
                source: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAgAAAAICAYAAADED76LAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAAJElEQVQYlWP8////fwYkwMjIyIjMZ2IgAChXwIgugO4mOrgBAOMJCAuHYoD2AAAAAElFTkSuQmCC"
                fillMode: Image.Tile
            }
            Image {
                id: img
                anchors.fill: parent
                smooth: false
            }
        }
    }

    footer: Frame {
        TextEdit {
            id: txt
            width: parent.width
        wrapMode: Text.WrapAtWordBoundaryOrAnywhere
        }
    }

    function grab() {
        scratch.grabToImage(function (result) {
            let kk = System.image(result.image);
            console.log(kk.width, kk.height);
            txt.text = kk.toDataURL();
            img.source = txt.text;
        } );
    }
    function getColor(ch) {
        return {
            "r": "red",
            "g": "green",
            "b": "blue",
            "c": "cyan",
            "y": "yellow",
            "m": "magenta",
            "k": "black",
            "o": "orange",
            "R": "darkred",
            "G": "darkgreen",
            "B": "darkblue",
            "C": "darkcyan",
            "Y": "#8B8000",
            "M": "darkmagenta",
            "K": "grey",
            "p": "pink",
            "P": "darkpink",
            "w": "white",
            "W": "white"
        }[ch]|| "transparent";
    }
}
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAMQnicpVbrb+M2DP/uv0LwvjhDoaZFd9f5cAOSNNfLtVmavtLudsApjmK7kSVPlucYu/zvE/3Iw48W2PhBIfUjZZIiqfhBKKRCUzWNfWeFTvHJL4Z/sIcHgispWNQIXpNUxCpCJ3vYXwETnPmcGjfEpegfA2nKllCKkEqVor+JRFIkkY0UXavhwlcYGByFzFfW8Z/8uIOXPlNUWhJ9/A1JzCh3ldc5PMbnCjnaNRuNifJwQNYWxhgO1nxYMc1tgT5JEpR+lXRf+FHZBvIXOzdrIAC28R0DhZoyxiiEYsPYSSAbICVJmK+ZmCQgw1qI83m+YiPcF0Mj3LfNxR39bxFvF3AjiyJfjO+1yJe6LvCSBD5LbWRe0BfyGKM7wiM0FlyYNX3BIccDj3CX6oxOFXYIY9cELtmVZN45sNgYda7p3tY26h5sEO54QkZ4LpQSgY1CIql2NBcPNEeKBi3XHTmSKMerY4EuUMdXM3+hPDurvVadz9R3PWVndV7UYE33loYUEtDgBlAgFpTlJzTib5gDHfSKPmjEF1TnzIeft42KPr0giti5N8C22hX+NqZl57OjdAmw6kVW6U0ngVJ7G9Orekl+XyevKnnFhb2upYMT0kYuVQPgrCI9XzNnv3VabTeNSH1309oGGVvtgfW2wrMY0TE63WJz4qxcKWKuK7ot7UU45k/nvxKzoecamqTSBBZcN/rxA5100M/otNuoWzaDtdcNbTajYPds7FPZ2fphYGXUNaVIxNKhOqAF1KwPRx2H3P0wJxF9d3bkP/Ynt0n36tIVPU2/3z14wwcX2GwZDXrP+udiePH+3TVsDJ76o9nTWHPvh3qZrHuXj1fJ2RywL0M2nD5On9ns5vxY0zJ5XiXjl1E6ehn/cTpyewPvKRm5sTs5CybS7fcm4y+DXvz5WVycgn1vyD7dr+7iaTAY1MclRDnW/WTn+cD3PqMtpfFa0mCa+YH7H5MZCAFXvCQsavt4zhXVudT6VJdTtUpbXtfsZV0ffrdo1f2i3uKJJGGeEzgQz7TYUzMhF30ociLTiezxNPGopC3+xdxRvuAIHhyrs+dOMfExAPciy6a11bYkjWKmOhX3GVVotUIf0V0a6TbBWbUVurnQ+VBpNh4JRjETrrVa5cEd6SNwPnoq2joz2b8i/QGtogSMmYfba6uipm8X51WvFUubncoGFfqbSgbKAeZ4+3FJqmLJK4Ga0tQdJenCPDrcd2HflZTyKjIHZM5iWgUcAJyU1CxSAFLKmEiqUAAQ5JMrUsVW+Yf0qKsiAhAh4f9GFbo1swkhVw0xXZZYY1z9Em2KbVCCTfE9m9mY7Z93u90qNi4NW4K8KvKcVoEQgNDnteBvyhObwATAxPNVLYLZDtlV0FfH+6Zntal0LqO8Mc2ypjb/AvY7Gng=)