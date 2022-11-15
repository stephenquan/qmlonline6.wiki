Encapsulates a simple table model.

# Properties
 - [columnCount](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-tablemodel.html#columnCount-prop) : int
 - [rowCount](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-tablemodel.html#rowCount-prop) : int
 - [rows](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-tablemodel.html#rows-prop) : object

# Methods
 - [appendRow](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-tablemodel.html#appendRow-method)(object row)
 - [clear](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-tablemodel.html#clear-method)()
 - variant [data](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-tablemodel.html#data-method)(QModelIndex index, string role)
 - object [getRow](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-tablemodel.html#getRow-method)(int rowIndex)
 - QModelIndex [index](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-tablemodel.html#index-method)(int row, int column)
 - [insertRow](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-tablemodel.html#insertRow-method)(int rowIndex, object row)
 - [moveRow](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-tablemodel.html#moveRow-method)(int fromRowIndex, int toRowIndex, int rows)
 - [removeRow](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-tablemodel.html#removeRow-method)(int rowIndex, int rows)
 - bool [setData](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-tablemodel.html#setData-method)(QModelIndex index, string role, variant value)
 - [setRow](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-tablemodel.html#setRow-method)(int rowIndex, object row)

# Detailed Description

The TableModel type stores JavaScript/JSON objects as data for a table model that can be used with [TableView](https://doc.qt.io/qt-6/qml-qtquick-tableview.html). It is intended to support very simple models without requiring the creation of a custom [QAbstractTableModel](https://doc.qt.io/qt-6/qabstracttablemodel.html) subclass in C++.

![image](https://user-images.githubusercontent.com/6844287/201826237-86c90d9f-9253-4c2e-a1db-fdfb8bde75db.png)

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
        delegate:  TextInput {
            text: model.display
            padding: 12
            selectByMouse: true

            onAccepted: model.display = text

            Rectangle {
                anchors.fill: parent
                color: "#efefef"
                z: -1
            }
        }
    }
}
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAGgXicrVTBbpwwEL3zFSN6bdkmbS9IPeyu2qqHpEl3lUvVg9cMixVju8YkpSv+vWNIaBzQhlQxEoI382bmjT0WpdHWwaW7rAW/jkTwm6y1clbL6h+eSLarkl+lLHWGZIgu2B7hALQi/9qyncQrgbdw6P79YooX2lZJLqRMwTCLyg1GrmVdqo1hXKh9CieDwerbCXSna5VVKyzYjdA2hc+S6vQ5k43TZulWnT0a/Lsy076sM//9oK6h3s6w7gohKZmojGRNCjEvkF9jFkM7n8NKqsA9i5LbWrhtY/D5rHNW/gfrwgre0QLeYgGfGC9840FUoBWCo6JA59CxwBXMAWcKdgTaDC1mQQAiVin8CDC/DiPkYTpjtUHrmvucHKVc9KcimSTe7UoKOZMVvp706XeBDs60eeg4dWRpjMT4iJ/vMfl9sUypBjalcMUx9665lDn58Hbk1I55080ZNDpbPyHx/dMSv1Hp+zkaz9kNyhniTl9G3Mts4IopemaoW5M6RaMwZ/veTSoMkJ/RGKehwz1zFAC2+Nt9VaZ2j7rgCE/7eym5m8vAbliW9ZfeaYBXFJq7VXOm6wr7gxHOr1ZLztE439kgPHzskobe3ykYnQqJE5t09MK+XzSi/gKOX2Hun3jk8CeFNycB2j7qWBu10V9spp38)

The model's initial row data is set with either the [rows](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-tablemodel.html#rows-prop) property or by calling [appendRow](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-tablemodel.html#appendRow-method)(). Each column in the model is specified by declaring a [TableModelColumn](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-tablemodelcolumn.html) instance, where the order of each instance determines its column index. Once the model's [Component::completed](https://doc.qt.io/qt-6/qml-qtqml-component.html#completed-signal)() signal has been emitted, the columns and roles will have been established and are then fixed for the lifetime of the model.

To access a specific row, the [getRow](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-tablemodel.html#getRow-method)() function can be used. It's also possible to access the model's JavaScript data directly via the [rows](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-tablemodel.html#rows-prop) property, but it is not possible to modify the model data this way.

To add new rows, use [appendRow](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-tablemodel.html#appendRow-method)() and [insertRow](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-tablemodel.html#insertRow-method)(). To modify existing rows, use [setRow](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-tablemodel.html#setRow-method)(), [moveRow](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-tablemodel.html#moveRow-method)(), [removeRow](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-tablemodel.html#removeRow-method)(), and [clear](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-tablemodel.html#clear-method)().

It is also possible to modify the model's data via the delegate, as shown in the example above:

```qml
        delegate:  TextInput {
            text: model.display
            padding: 12
            selectByMouse: true

            onAccepted: model.display = text

            [Rectangle](https://doc.qt.io/qt-6/qml-qtquick-rectangle.html) {
                anchors.fill: parent
                color: "#efefef"
                z: -1
            }
        }
```

If the type of the data at the modified role does not match the type of the data that is set, it will be automatically converted via [QVariant](https://doc.qt.io/qt-6/qvariant.html#canConvert-2).

# Using DelegateChooser with TableModel

For most real-world use cases, it is recommended to use [DelegateChooser](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-delegatechooser.html) as the delegate of a [TableView](https://doc.qt.io/qt-6/qml-qtquick-tableview.html) that uses TableModel. This allows you to use specific roles in the relevant delegates. For example, the snippet above can be rewritten to use [DelegateChooser](https://doc.qt.io/qt-6/qml-qt-labs-qmlmodels-delegatechooser.html) like so:

![image](https://user-images.githubusercontent.com/6844287/201826449-52885fd5-1488-4fd2-a5b8-7823ca08dfb5.png)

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
