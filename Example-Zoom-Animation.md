You can [Try the example online!](https://stephenquan.github.io/qmlonline/?zcode=AAAKEHic7VbBjtowEL3zFRbqAaQqIiAODephSyt1JVot3VV7XeMMxFrHTp2xAK34945DgIQsUKRtTzuHyBm/Gb+Z58SWaWYssilOnRRPLVl7DcZGozUqP/ZP+No4zFutO74A9txiZDMunhbWOB1H7AcI5HqhaI4Jo4yNWHumCNBmmwJcPBLgMdDUA5994rZM4807HKLRFI6wQoomV7gLPg3pX4YMqhCjx85a0HirY1iNE+IMRD9HovpTwjKwkBFt6GRU5w12RAXd7RZpKvVUmuFNUiYfF+49V7Wo4JdxIXEdsV7Q2zsnMkdPrrKUN65FYmweCCII9lb7xT3ZGoh0VJJS/pIxJhEtTFiqByENRCJVTAGeWLD08y9GfgW5SPBMaFIAarGpiUFF7EPNSS5YcISI+Ryfy7ejorxttXsstXz3LH33N48NXMYVIEJQar2wsG7XQIe+bv5Suv6bdK8h3ccj+78iDt5EfA0Rv4F2/0i4+93/9ki9/X947901eS6VajRYaomSK1/OtiiS9rBq+Sv/4tWhM8dynRPcnw41mvfw21FSynOjZcpfQHi74y6HCoDFzhbDiA17vcqqhwDLlYKzSb19d+kMbDVzZk0G1m/Cdrkd2yM2tyYtduWIoYlY6AeXKBTVCZJpm93QiVvmCYPhFXk2Z2Wttnol8Uynryo13JXau0TxVIn7+OHp+MbOnDstCnLlBaDY/d1KIflSokhYc8Kb4DmwXkT9QGe3OcJRExHWEP3R0Wc6505hDTIYnWY8NnRV07SDA7rc0Ji+Sn+lmWJAfVET+sRtp3G/eb/l1m1t/gAcj8pV)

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
        opacity: 0.0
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
        initialItem: Item { }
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
    
    Component.onCompleted: Qt.callLater(stackView.replace, page1)
}
```