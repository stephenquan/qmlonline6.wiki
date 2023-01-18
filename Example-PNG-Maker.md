```qml
import QtQuick 2.15
import QtQuick.Controls 2.15
import QtQuick.Layouts 1.15
import qmlonline
Page {
    
    property var rows: textEdit.text.split(/\n/).filter(r => r.length)
    property int cols: Math.max(...rows.map(r => r.length))
    Frame {
        x: 10
        anchors.verticalCenter: parent.verticalCenter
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
        x: parent.width - width - 10
        anchors.verticalCenter: parent.verticalCenter
        background: Rectangle {
            border.color: "#8c8"
            border.width: 2
            color: "transparent"
        }
        padding: 2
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
        anchors.centerIn: parent
        background: Rectangle {
            border.color: "#8c8"
            border.width: 2
            color: "transparent"
        }
        padding: 2
        Item {
            implicitWidth: (cols || 1) * 20
            implicitHeight: (rows.length || 1) * 20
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

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAANknic1VZtb9s2EP6uX0GoX+Qto+0MAwKtDtC4ewmWYE2aLRi6AqFlRuJMkSpFRxZW//fd6cWWaNkY1k87GDSPzx15r6REmmljyZ29W4toRc7p9DtP9NboXCtrtMwHwRtW6rXNybSDfUqlVlIo7r1jMSd/ewSoGjKjM25sSV6YIUYXeUgs39gflsJSnNA8k8IG4z/VeESfhbTcBIbMLomhkqvYJqP+NkJZEoFpIbllNqEp2wSUUtwY5pmjWuv+aFja2oS0Ccl0suOYihJtcvoC24uIyTlXYENIMmZg5izvtB4aHzrbIonl3r0egIthb+WJImVA1cRrmGbB23PIe8gVRVaPFVsUyOPYsItFPVIv67KZl3V1a3ZPX8zS3YBmVF7Ug/fU8/cZaoo+s1TIMiT+W/4X+31N3jOVk1uttN+T1QrjO0+YijlE9M5SyIC8YVgcsWGL0U566+3HgTw3SSzE0ibkG9L+f3H6FyxaxUavFVh3zyMLhkru1MJCmyU3FIpVw37+q4vowh8SqIwKyXkPa7WsgQjVtviO00gZWy6Firva15anA1WZR4bZKOmvp9B7kbCPtQXYVoP4z1zEiQ2r9m1aqyd3zzOOuXGORUr1ksta8wA7oVb51m152OBaLTmkVODfaYXmqnnLLAtrC3A6qNPYd+D63sbh5HbppFFIZbiz/6hMUwXTowJJk4TjEk3NxNzOcRY0IfhQGfdxNKi3PVjtr2wHO22w3dpOiqpWuVZtD/1fm6bfHAGWCPn8mUxH5CtyPjnZKEGnU47pXKf7l7JLbRjhLZQHIWwp12sT8ZA8LbHGBW41zl/irzepPHsNEwITlc/8xNosHI/xkSi+pdrE4/PJZIKiPnkRvLjSm5k/IRMwDn7+pffaQGIILvqkrMYq0jMf0KYE6zmaN/OLRFjujzt6U1dx2lGc7hRfcd7Xq9Wm/1oPfbh8OggMSt1CT4d1fOmDkPxIQZ9KAt6YIo3/Y3JSrbFknpnMjx1+0E3PoIPvjttVpz40Nv2zm57ovnl93LCsjg1uSh+BfWMfoZ+usCeZKX81b1RZJNzwE3auVWSFVgTf4WDUMat5YSgCD7qKbLCTDgzP19KOHDckt2S1IjPyvsyhBWlVyY1szYy+d1pc5VpyKnUcrFa1k2ewBa1LxZGGCFUfmXAAiFiN1+Fv9zeBIwaZpnVHgWCrsxfZkkZ+60SgvWijpOuX4XZtlOOob3y4mAxf+mf99RjXY8O5cpEFIgu55i4QIRCV7ECjRKDkUurChVKEMJ7KMhdb1QfB7ewiGhFt8DPMhe4RgqJZDfj0U4sN+nXVokO+zVtwyL8//OpJuLqAO8zFblvFI07+0sS5dIEMgUyoA+fftTsOgQWC9e3nII97ZF9BH6LkI7wDvZepramt9w8REYZX)