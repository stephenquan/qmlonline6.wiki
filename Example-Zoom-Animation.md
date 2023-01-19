You can [Try the example online!](https://stephenquan.github.io/qmlonline/?zcode=AAAJkXic7VZNb9swDL3nVwjBDs3FsBPkMBs7dNmAFeiGdh26axWZsYXKkiFTSIIi/32U43i20/QD6HYqD0FMPVKPfLRkWZTGIrvGayfF/Uj2HoOF0WiNqob+S741DqvR6IpnwB5GjGzJxX1mjdNpzH6CQK4zRWtMGGVszMZLRYAx29Xg+icHngIt/eLLz9w2abx5h0M0msIRNkjR5IoOwach0+chsy7E6IWzFjRe6BQ2i5w4A9GvkKjeSlgHFkqiDWcl1XmOZ6KDnkzqNJ16Os3wJimTj4taz6taVPMruZC4jVkUhK3zUlboyXW28sa1yI2tAkEEwV5ov7kn2wORjkpSyt8yxTymjQlL9SAUgcilSinAEwvWfv3RyG8gsxyfCM1rQC+2MCmomH3sOckFGUeImc/xpXkaFOVtr91do+WHB+m7v7s7wpVcASIEjdaZhe24B/rb190LpZu+gXThu3SfBvZ/RZy9i/gWIn4H7f6RcDeH83agXnsOt95Dk1dSqaMGSy1RcuXLiZth6OzaHOVfvTp051iuK4L726FH84pbrhSocy0L/si6tx+uWILtIFhpTQnWT8q4mZlxwlbWFPXoJAxNfYYnLHW2jonZPAw77A52I6iP+8yGrsQmRxTMX5hj2OVu5RuJTxT+qqKiQ1Hhc4ROFdTGz0/HHw3KymlRk2vu43oYJ51CqrVEkbPjBW+CV8DCmPqBzu5zRMkxIuohpsngrVlxp7AHmSWnGS8MfTlpmtKAvjXoP70kp78woslo9wdzbqo1)

```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts

Page {
    background: Rectangle { color: "black" }
    
    header: TabBar {
        TabButton { text: "Tab1" }
        TabButton { text: "Tab2" }
        TabButton { text: "Tab3" }
        onCurrentIndexChanged: stackView.replace(pageAt(currentIndex))
    }
    
    Page {
        id: page1
        background: Rectangle { color: "black" }
        opacity: 1.0
        ListView {
            anchors.centerIn: parent
            implicitWidth: contentItem.childrenRect.width
            implicitHeight: contentItem.childrenRect.height
            model: 9
            delegate: ItemDelegate {
                text: `Button ${index}`
                palette.text: "grey"
            }
        }
    }
    
    Page {
        id: page2
        background: Rectangle { color: "black" }
        opacity: 0.0
        ListView {
            anchors.centerIn: parent
            implicitWidth: contentItem.childrenRect.width
            implicitHeight: contentItem.childrenRect.height
            model: 9
            delegate: ItemDelegate {
                text: `================ ${index}`
                palette.text: "grey"
            }
        }
    }
    
    Page {
        id: page3
        background: Rectangle { color: "black" }
        opacity: 0.0
        ListView {
            anchors.centerIn: parent
            implicitWidth: contentItem.childrenRect.width
            implicitHeight: contentItem.childrenRect.height
            model: 9
            delegate: ItemDelegate {
                text: `Menu ${index}`
                palette.text: "grey"
            }
        }
    }
    
    StackView {
        id: stackView
        anchors.fill: parent
        initialItem: Page { }
        replaceEnter: Transition {
            ParallelAnimation {
                NumberAnimation { property: "opacity"; from: 0.0; to: 1.0; duration: 500 }
                ScaleAnimator { from: 1.5; to: 1.0; duration: 500 }
            }
        }
        replaceExit: Transition {
            NumberAnimation { property: "opacity"; from: 1.0; to: 0.0; duration: 500 }
            ScaleAnimator { from: 1.0; to: 0.5; duration: 500 }
        }
    }
    
    function pageAt(index) {
        switch (index) {
            case 0: return page1;
            case 1: return page2;
            default: return page3;
        }
    }
    
    Component.onCompleted: stackView.replace(page1)
}
```