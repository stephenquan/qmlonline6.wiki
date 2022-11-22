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
`rrrrrrrr
rrrrrrrr
rr....rr
rr....rr
rr....rr
rr....rr
rrrrrrrr
rrrrrrrr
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
            "b": "blue",
            "o": "orange",
            "w": "white",
            "b": "black"
        }[ch]|| "transparent";
    }
}
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAKJnicnVZtb9s2EP7uX0F4X+QhoBMjazsVHaDIbqs2nuu8OVlXoLRMS4wpUqWoycbq/76jJDu2XhJg90E+8Z473TvNolgqjaZ6mjJ/hQb47LcOOzrDrhRaSZ40Ci/JRqY6QWcHsh8Rl4IzQTtfSEDRvx0ElD9iJWOq9Ab9QxRSMktspOlajxZMY8PgJOZMW/2/Rb+Hl4xrqiyF3v2BFOZUBDrsHZthQiMfXLPRmOgQR2RtYYyNYeDjimqha+i9ItHOrx3dlH5Ujg2xxZObNaER2J3vqqTOAYONLy8wVa3vtQ8sIf14SSLGNzbqDukjuUvRNREJGkshuzW8FCYUNyQioOD4VGOfcH5JTC4DRea9I41tp841pWdto9OjAyL8UKoEz6XWMrJRTBQFR4vXI6SnadSS1cRXRPthXRZBH/hMz9hCh3Ze4lbMR8qCUNt5O5WlrmGvaExNAhrcMBTJBeWFhUb5C+qGjloSDHliQSFnzPy8rFSOw5BoYhfeGLZVr/S3MS1PPvsaWoBXC1mlF500tLH3MT2Ly4p6nT0LCsuCPY+C4KSyUUC1azirTM/X3NlvvVbdbaOkfrptHYOcrc7Aet/heYyojwZ72Zz4q0DJVEBHt6W9DKf7y5vfSbdh5hqGpDIElik3+vkTnfXQr2hw2ojdDYN1MA1tOl70tJ0PaTfZsH/5LuoaKJGp8ikEtDA9y4ypfiyCt3OS0FfnJ+zuYnKVnX7+EEgH6M/r23B0Gxg2f3iu8wA/w9Hw9atLc+DeX3iz+zFwr0fwmKydD3efs/O5kX0a8dH0bvrAZ1/e9IGW2cMqGz96G+9x/NfACxw3vM+8IA0m59FEBRfOZPzJddKPD3I4MPrOiL+/WV2n08h16+vSRDmGebKLfOAbxmlLazyXNLPNWBT8z2RGUpoSLwlP2j5ecGV3LgFPoZ2qXdpyieUX2Pr4u+WoHjb1Xp4pEhc5MQbxDF4dPZNqcWGanKjNRDlik4VU0Rb/UuFrJgUyF47VO3Cn3PjYCG5knk1rj7YUTVKuexX3OdVotULv0PUmgTHBebeV2OKl97YybCKRnGIuA2u1KoI7ARO4WD0VNGQm//MBHwCIlmbN3F5dWhUYVBcXXQ/Anc4TZItK/LaSgd0C88PDuBTVqRKVQLuqCxOl6KJ7cnw+N+dzntKqQBqBVOaur4oyI8pCpmuS0hpsrYNN9NUPv8Gi6GowlhRd0d0FtP0PyvGRRg==)