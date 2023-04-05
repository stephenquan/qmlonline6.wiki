```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
import QtQuick3D
Page {
    id: page
    background: Rectangle { color: "#848895" }
    RowLayout {
        anchors.fill: parent
        TaskGalleryView {
            Layout.fillWidth: true
            Layout.preferredWidth: 100
            Layout.fillHeight: true
            model: VisualModel {
                id: visualModel
                model: tasks
                filter: t => t.taskId % 5 === 0
                delegate: TaskItemDelegate {
                }
            }
        }
        ListView {
            Layout.fillWidth: true
            Layout.preferredWidth: 100
            Layout.fillHeight: true
            model: tasks
            delegate: ItemDelegate { text: taskId }
        }
    }
    TaskListModel {
        id: tasks
    }
    footer: Frame {
        RowLayout {
            width: parent.width
            Button {
                text: "0"
                onClicked: visualModel.filter = null
            }
            Button {
                text: "5"
                onClicked: visualModel.filter = t => t.taskId % 5 === 0
            }
            Button {
                text: "2"
                onClicked: visualModel.filter = t => t.taskId % 2 === 0
            }
            Button {
                text: "P"
                onClicked: tasks.populate()
            }
        }
    }
    Component.onCompleted: tasks.populate()
}

//  TaskListModel.qml
import QtQuick
import QtQuick.Controls
ListModel {
    function populate() {
        for (let i = 0; i < 10; i++) {
            let taskId = Math.floor(Math.random() * 1000);
            append( { taskId } );
        }
    }
}

// TaskGalleryView.qml
import QtQuick
import QtQuick.Controls
GridView {
    cellWidth: 100
    cellHeight: 100
}

// TaskItemDelegate.qml
import QtQuick
import QtQuick.Controls
Frame {
    width: 100
    height: 100
    ItemDelegate {
        text: taskId
    }
}

// VisualModel.qml
import QtQuick
import QtQuick.Controls
import QtQml.Models
DelegateModel {
    property var filter: null
    onFilterChanged: Qt.callLater(reset)
    groups: [
        DelegateModelGroup {
            id: allItems
            name: "all"
            includeByDefault: true
        },
        DelegateModelGroup {
            id: newItems
            name: "new"
            includeByDefault: true
            onChanged: checkNewItems()
        },
        DelegateModelGroup {
            name: "visible"
        }
    ]
    filterOnGroup: "visible"
    function reset() {
        allItems.setGroups(0,allItems.count,["all","new"]);
    }
    function checkNewItems() {
        if (newItems.count < 0) return;
        Qt.callLater(checkNewItem,0);
    }
    function checkNewItem(index) {
        let item = newItems.get(index);
        let visible = true;
        if (filter) {
            visible = filter(item.model);
        }
        newItems.setGroups(index,1,visible ? ["all","visible"] : ["all"]);
    }
}
```