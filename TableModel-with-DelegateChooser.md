# Using DelegateChooser with TableModel

For most real-world use cases, it is recommended to use [DelegateChooser](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-delegatechooser.html) as the delegate of a [TableView](https://doc.qt.io/qt-6/qml-qtquick-tableview.html) that uses TableModel. This allows you to use specific roles in the relevant delegates. For example, the snippet above can be rewritten to use [DelegateChooser](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-delegatechooser.html) like so:

```qml
import QtQuick
import QtQuick.Controls
import Qt.labs.qmlmodels

Page {
    TableView {
        anchors.fill: parent
        columnSpacing: 1
        rowSpacing: 1
        boundsBehavior: Flickable.StopAtBounds

        model: TableModel {
            TableModelColumn { display: "checked" }
            TableModelColumn { display: "amount" }
            TableModelColumn { display: "fruitType" }
            TableModelColumn { display: "fruitName" }
            TableModelColumn { display: "fruitPrice" }

            // Each row is one type of fruit that can be ordered
            rows: [
                {
                    // Each property is one cell/column.
                    checked: false,
                    amount: 1,
                    fruitType: "Apple",
                    fruitName: "Granny Smith",
                    fruitPrice: 1.50
                },
                {
                    checked: true,
                    amount: 4,
                    fruitType: "Orange",
                    fruitName: "Navel",
                    fruitPrice: 2.50
                },
                {
                    checked: false,
                    amount: 1,
                    fruitType: "Banana",
                    fruitName: "Cavendish",
                    fruitPrice: 3.50
                }
            ]
        }
        delegate: DelegateChooser {
            DelegateChoice {
                column: 0
                delegate: CheckBox {
                    checked: model.display
                    onToggled: model.display = checked
                }
            }
            DelegateChoice {
                column: 1
                delegate: SpinBox {
                    value: model.display
                    onValueModified: model.display = value
                }
            }
            DelegateChoice {
                delegate: TextField {
                    text: model.display
                    selectByMouse: true
                    implicitWidth: 140
                    onAccepted: model.display = text
                }
            }
        }
    }
}
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAIRXicrVXLctowFN37K+6wzpgmTTee6QJo01XSZGDSRacLIV9sTWRJlWQShuHfe20TA7UCTgZ5I9/nOUcvURhtPTz4h1Lwp0gc/MYTrbzV0u3ssWRzF/8tZKFTJEd0zzKEdQQ0Zmwu8VHg8/a/GkzxXFsXL4SUCRhmUfnWybUsCzU1jAuVJXDZOqx+DljnulSpG2POlkLbBG4kYax6xlOvzciPa3/UxtcQkwbWbTXfw9XirR2TGgisIRXOSLZKYMBz5E+YDmDTP4cVhMC/K2VhS+FnK4Pvz7pjxQey7q3gddpB3nAI3xnPK+FBONAKwRMo0Auos8DnzANnCuZktClaTA8KUKJL4PeBrRrrjmW/nbHaoPWr154cpRw2uyIOJm5XJYEFkw4vgjHNKtDGCbtbxUmRkTESB0fiKo0p7odlSq1gWgifHwuvxaXO8ZdPnaBNNy8sTsvR2/IExevTFH8S9KwPxzu2RNmD3NV5yJ1nAcdM0deD3YTYKToKfZbvc5DhgeVP1LXTocOMeSrwbTub5Fo7tP9JseeldgGdmgOQQBfErsWk0nGsX07JXN+B8fYOCIZqNdNZJjvB8PW1ygktNh9jd3mE3dQI9Ta5JZMl9qP2WIXSfSgWIkSwrnReejsSM3zxNwJl+gYNT/4+LBxV5H68utWlw+ZWCMbRG00PovC/ROpz0ve6u38aUUaco/EhPSpIveVoZptoE/0DP10Jog==)

The most specific delegates are declared first: the columns at index 0 and 1 have bool and integer data types, so they use a [CheckBox](https://doc.qt.io/qt-6/qml-qtquick-controls2-checkbox.html) and [SpinBox](https://doc.qt.io/qt-6/qml-qtquick-controls2-spinbox.html), respectively. The remaining columns can simply use a [TextField](https://doc.qt.io/qt-6/qml-qtquick-controls2-textfield.html), and so that delegate is declared last as a fallback.

See also [TableModelColumn](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-tablemodelcolumn.html), [TableView](https://doc.qt.io/qt-6/qml-qtquick-tableview.html), and [QAbstractTableModel](https://doc.qt.io/qt-6/qabstracttablemodel.html).

https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-tablemodel.html#using-delegatechooser-with-tablemodel
