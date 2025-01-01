Try it [Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAJWHic1VXdb5swEH/nr7jRl24aBkNZ0qzpQ/vSSovUdpP2OhdcQCE4Mk5oOuV/39mGNCnph6btoRZGPt/vPn53NhSzuZAKrtX1okimTrEjknNRKSnK+un+N7YSC1U7Vyzj8NsBHDeisbutrAerklzImtwVZTmCOZO8UhvlpeKzLawe1gGZS37HpeTpzyJVeWdIGi3BJwjBh2ifnQ5zwYssVyNQcsF3MFes4k/CbaeYYAQuL6temt24Zck0k2JRpSO44YliVVaiQ7gVMuUSF4kohRyBezBMhu5XaGzuIaxh3XOG5SyLpFAtwQlTOZkV1eE2088d79xQ+ojMyfBZTx3vHc899JylaVFlmFZPdTl77OVzRdrbx+1Ri4VMOBZBFSUn9TJz98K0n4lIEWiikh+I7gH7VfsnKSYsyTHwHSvrfkzDYSaEbsoLiI5lzbDaL/C0wO/FA4KvFalxcdj2tm3qK6wfpfUb7o3m3p6o3vF/d1fkfx/Vd30O1s7acXwfumvmnOAL7mdlVY/dXKn5yPebpiFNRITM/DAIAl9nB8uCN2fifuwGEECoH/fUOZHYLNCbLqzM2yQ3dlHbJmjXuqhjt8kLxV1/y44+NaRbhnRjeMD5rp01o2+20xxODfHHiv8d9SjEB6k7Jx88D86ZBM/DAHP8EEONv7wpH7uVqHiXQsrkFH9ILqRj15lAQIYQBc4SPBo4JRyBd0xiJwf6xUhaWAKqcvCOSKRxkV7TmByhEHX7JYQkBi82tvEGFhtMCZ7WamWJjsngBaBRW6TxSKlN51grI/AGJnpkpUHn2qB0YW0VJqyCC87SV0ox53LR1SGMSYgXlEGE7vTUtaU4B3v2MIvdYGciXb0SrGLL1SZYCLbKmkBkQlASmWlDWFKaHbbHo4TqJoQGFpvZwhCvSzjURQlMq4bPgtDe+tPu9gb0qEmnZWfP6C/nD7VBUGI=).

```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
Page {
    RowLayout {
        anchors.fill: parent
        Item {
            Layout.preferredWidth: parent.width * 2 / 3
            Layout.fillHeight: true
            Pane {
                anchors.centerIn: parent
                background: Rectangle { border { color: "#8c8"; width: 2 } }
                implicitWidth: Math.min(parent.width, parent.height) * .8
                implicitHeight: implicitWidth
                padding: 2
                Image {
                    anchors.fill: parent
                    source: "tile.svg"
                    fillMode: Image.Tile
                }
                Image {
                    anchors.fill: parent
                    cache: false
                    smooth: false
                    source: "sample.svg"
                    sourceSize: Qt.size(width, height)
                }
            }
        }
        Item {
            Layout.fillWidth: true
            Layout.fillHeight: true
            Pane {
                anchors.centerIn: parent
                background: Rectangle { border { color: "#8c8"; width: 2 } }
                padding: 2
                Image {
                    anchors.fill: parent
                    cache: false
                    smooth: false
                    source: "sample.svg"
                    sourceSize: Qt.size(width, height)
                }
            }
        }
    }
}

// tile.svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20">
<rect x="0" y="0" width="20" height="20" fill="white"/>
<rect x="10" y="0" width="10" height="10" fill="#eee"/>
<rect x="0" y="10" width="10" height="10" fill="#eee"/>
</svg>

// sample.svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32">

<!-- Car -->
<path stroke="none" fill="darkred" d="
M 0.8 30
v -10
l 4 -9.5
h 16
l 4 9.5
v 10
h -4.3
v -3
h -15.4
v 3
h -4.3
l 2.5 -5.5
h 5
v -3
h -5
v 3
l -2.5 5.5
l 16.7 -5.5
h 5
v -3
h -5
v 3
l -16.7 5.5
l 2.5 -11.5
h 19
l -3 -7
h -13
l -3 7
l -2.5 11.5
"/>

<!-- Man Head -->
<path stroke="none" fill="peru" d="
M 25.2 2
a 3.5 3.5 0 0 1 0 7
a 3.5 3.5 0 0 1 0 -7
"/>

<!-- Man Body -->
<path stroke="none" fill="navy" d="
M 22 9.5
h 7
l 3 7
a 1.3 1.3 0 0 1 -2.5 1
l -.8 -1.1
v 12
a 1.5 1.5 0 0 1 -3 0
v -8
h -0.5
v 8
a 1.5 1.5 0 0 1 -3 0
v -12
l -.8 1.1
a 1.3 1.3 0 0 1 -2.5 -1
l 3 -7
"/>
</svg>`
```