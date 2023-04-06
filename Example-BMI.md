You can [Try the example online!](https://stephenquan.github.io/qmlonline/?zcode=AAAPLHic7Vddb9owFH3nV1jsBVY1DXR0KNvL2rViUqutH+u745jEIrEj56Ytnfjvu3EgOCFQ9jBpnYpEVV+f6/vhcw+JSFKlgVzDdS7YrCNqS+dMSdAqzpr2SzpXOWSdHzTk5FeH4EcEHkmokGaRapVyDXPiKxWThIMWzCOgc17fDlTux5w8hh5+L0UG94I/OizXmkv4JgP+1IqPwMNvK568J67jDlrd/EQUccgR6UWAwAj6BjfNJQOhJAk5nCbijj9BD7H9ZWWmuikpTOQzGYydkdsnmkOuJen+xKD6kYswgu6nFvhw5LgWfMJpDNG8FXrs1qDfH1oOrjZ9nvGlfWH+rrphJx3YbarMjyKAyCMD161MkYnjkZQWjXTKZbWbqIDHHua3dkADDylwj1xSn8dW0FrjNZZLApGlMWU8waM9ckUhcqif9UhPmAs7rFJ3Hpq32Sf92sEtqdvpN+2AN+mRMswB6bKkW9ueIrudVAkJt+IZSxmMC2oMEGqnXM9ApZQJmCMYE3edIdLIBtfTUlo8Ywwaf4lFKMv6C3Y5Zj05QwPXNRe8cxBsi8N9i4NP2SzUKpd41zecAZVhzBvXYXBKI1EdpmKlPdJ9xxjrboCq3fF0XN9ddDb/i7Dpcdn4bZEbUX1s06zbhlhe7HFtb+UGmsqspGbd+dkjw5bEVk0sVeqr0NyMt7cm2qkCUMmdulPpZjk3WAm/Qs5bDreFgkE8P5dTpRk3kMoz1XzKkbTBZHXEKQ8Fxit5iaQaIllG7g6H8+L+LPiBDbcnAol3Mnp57NdqWpmpZEjIzPFN7dWsl8umOCw3zWpDJewxa9EGZD360rLl1+BMqjF43fIxC9/kYz/5mL5q+fgLQmDy21sH1ugdMvDRfVkF8LliqwysqFKSopr4uvmPZGG4KQsnlgm7fbhu9z8vEsMtItG02yJxhBKyp0QUD6mN4d+pFBvoN6n4/6XC/kHaQytseF0szECYuzPvGu8R2rfk40LTxG7oSiPWtGqoRHOj8pw33iEw1DFm9wGLWT/dVOgzFeeJLB/TGvfZNvLFpxw3LMIBdSGeeNAb9Lfw5+VjGu97O3m46Cx+A3VuNdY=)

```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
Page {
    id: main
    property bool metric: true
    property double wg: wgListView.currentIndex
    property double ht: htListView.currentIndex * 0.01
    property double bmi: wg / (ht * ht)
    function getBmiText(bmi) {
        if (bmi < 18.50) return "Underweight";
        if (bmi < 25.00) return "Healthy";
        if (bmi < 30.00) return "Overweight";
        return "Obese";
    }
    ListView {
        id: htListView
        width: 100
        height: parent.height
        model: 300
        delegate: Label {
            property real displacement: Math.abs( (index - ListView.view.currentIndex) )
            width: 100
            height: 100
            text: index + "cm"
            font.pointSize: 18 / (1 + displacement)
            opacity: 1 - 0.2 * displacement
            horizontalAlignment: Text.AlignHCenter
            verticalAlignment: Text.AlignVCenter
            background: Rectangle {
                border.color: "#ccc"
                color: "#8f8"
            }
        }
        highlight: Rectangle {
            border.color: "black"
            border.width: 3
            color: "transparent"
            z: 2
        }
        verticalLayoutDirection: ListView.BottomToTop
        highlightRangeMode: ListView.StrictlyEnforceRange
        preferredHighlightBegin: height / 2 - 50
        preferredHighlightEnd: height / 2 + 50
        currentIndex: 165
    }
    ListView {
        id: wgListView
        anchors.bottom: parent.bottom
        width: parent.width
        height: 100
        model: 300
        orientation: Qt.Horizontal
        delegate: Label {
            property real displacement: Math.abs( (index - ListView.view.currentIndex) )
            width: 100
            height: 100
            text: index + "kg"
            font.pointSize: 18 / (1 + displacement)
            opacity: 1 - 0.2 * displacement
            horizontalAlignment: Text.AlignHCenter
            verticalAlignment: Text.AlignVCenter
            background: Rectangle {
                border.color: "#ccc"
                color: "#ff8"
            }
        }
        highlight: Rectangle {
            border.color: "black"
            border.width: 3
            color: "transparent"
            z: 2
        }
        highlightRangeMode: ListView.StrictlyEnforceRange
        preferredHighlightBegin: width / 2 - 50
        preferredHighlightEnd: width / 2 + 50
        currentIndex: 70
    }
    ListView {
        id: bmiListView
        anchors.verticalCenter: parent.verticalCenter
        width: parent.width
        height: 200
        model: 600
        z: -2
        orientation: Qt.Horizontal
        delegate: Label {
            property real displacement: Math.abs( (index - ListView.view.currentIndex) )
            width: 200
            height: 200
            text: index / 10
            font.pointSize: 18 / (1 + 0.01 * displacement)
            opacity: 1 - 0.01 * displacement
            horizontalAlignment: Text.AlignHCenter
            verticalAlignment: Text.AlignVCenter
            background: Rectangle {
                border.color: "#ccc"
                color: "#ff8"
            }
        }
        highlight: Rectangle {
            border.color: "black"
            border.width: 3
            color: "transparent"
            z: 2
        }
        highlightRangeMode: ListView.StrictlyEnforceRange
        preferredHighlightBegin: width / 2 - 100
        preferredHighlightEnd: width / 2 + 100
        currentIndex: Math.round(bmi * 10)
    }
    Frame {
        anchors.horizontalCenter: parent.horizontalCenter
        y: parent.height * 3 / 4 - height / 2
        ColumnLayout {
            Label {
                text: bmi.toFixed(1)
            }
            Label {
                text: getBmiText(bmi)
            }
        }
    }
}
```