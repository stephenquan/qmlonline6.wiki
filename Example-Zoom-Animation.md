You can [Try the example online!](https://stephenquan.github.io/qmlonline/?zcode=AAAKAnic7VZRb9owEH7nV1ioD+UlSkA8LNEeOjZplbqpXafttcY5EquOnTlnAar47zuHQBMoUKRuT70HRM7fnb+77xJbFqWxyO7wzknx2JOdx2BiNFqjql3/DV8ah1Wvd8szYE89Rjbl4jGzxuk0Zj9AINeZojUmjDI2Zv2pIkCfrWpw/ZMDT4GWfvLpJ26bNN68wyEaTeEIC6RockWb4MOQ4WnIqA0xeuKsBY3XOoXFJCfOQPQrJKq/JMwDCyXRhsuS6rzCS9FCDwZ1mlY9rWZ4k5TJx0Vbz1ktqvmVXEhcxiwKwq3zRlboybW28sa1yI2tAkEEwV5rv7kn2wGRjkpSyt8yxTymjQlL9SAUgcilSinAEwvmfv3FyK8gsxyPhOY1oBNbmBRUzD50nOSCjCPEzOf43DztFOVtrd1Do+XFk/TdXz3s4UquABGCRuvMwrLfAT33dfVK6YZvIF34Lt3HHfu/Io7eRXwLEb+Bdv9IuPvN93ZHve13eOvdNHkmldprsNQSJVe+nLgZhtauzaf8i1eHzhzLdUVwfzp0aN7DH0dJKc+VlgV/AeHtlrsKWgCWOlv/jdk4DFu7PgdYrhQcTertuyumYNuZS2tKsH4I+8049hM2s6aopzJhaOrjITlJoa5OkEzr7IZO3CZPFIzPyLM6Kmu71QuJRzp9VqnRptTwFMVDJW7jx4fj9yZz5rSoyTUXgHr6B61CqrlEkbP9BW+CV8DCmPqBzq5zRMk+IuoghsnOazrjTmEHMkoOM54YuqppmuCALjf0n97Kw1eaaNBb/QX6M8Vx)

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
            SequentialAnimation {
                PauseAnimation { duration: 500 }
                ParallelAnimation {
                    NumberAnimation { property: "opacity"; from: 0.0; to: 1.0; duration: 500 }
                    ScaleAnimator { from: 1.5; to: 1.0; duration: 500 }
                }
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