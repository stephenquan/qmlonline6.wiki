```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts

Page {
    ColumnLayout {
        anchors.fill: parent
        spacing: 0
        MyTableHeader {
            id: tableHeader
        }
        ListView {
            Layout.fillWidth: true
            Layout.fillHeight: true
            clip: true
            model: SortFilterDelegateModel {
                id: sortFilterDelegateModel
                model: WorldCities { }
                sortRoles: tableHeader.sortInfo.sortRoles
                sortOrders: tableHeader.sortInfo.sortOrders
                delegate: MyTableRow { }
            }
            ScrollBar.vertical: ScrollBar {
                width: 20
                policy: ScrollBar.AlwaysOn
            }
        }
            Label { text: "sortRoles: %1".arg(tableHeader.sortInfo.sortRoles.join(",")) }
            Label { text: "sortOrders: %1".arg(tableHeader.sortInfo.sortOrders.join(",")) }
    }
}

// MyTableHeader.qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
RowLayout {
    Layout.fillWidth: true
    spacing: 0
    property int sortColumnIndex: 0
    property int sortOrder: Qt.Ascending
    property var sortInfo: [
        [
            { sortRoles: ["city"], sortOrders: [Qt.AscendingOrder] },
            { sortRoles: ["city"], sortOrders: [Qt.DescendingOrder] }
        ],
        [
            { sortRoles: ["subcountry","city"],
              sortOrders: [Qt.AscendingOrder, Qt.AscendingOrder] },
            { sortRoles: ["subcountry","city"],
              sortOrders: [Qt.DescendingOrder, Qt.AscendingOrder] }
        ],
        [
            { sortRoles: ["country","subcountry","city"],
              sortOrders: [Qt.AscendingOrder, Qt.AscendingOrder, Qt.AscendingOrder] },
            { sortRoles: ["country","subcountry","city"],
              sortOrders: [Qt.DescendingOrder, Qt.AscendingOrder,Qt.AscendingOrder] }
        ]
    ][sortColumnIndex][sortOrder]
    MyTableHeaderCell { text: "City"; columnIndex: 0 }
    MyTableHeaderCell { text: "Subcountry"; columnIndex: 1 }
    MyTableHeaderCell { text: "Country"; columnIndex: 2 }
}

// MyTableHeaderCell.qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
ItemDelegate {
    Layout.fillWidth: true
    Layout.preferredWidth: 100
    property int columnIndex: -1
    background: Rectangle {
        color: "#bbb"
        border.color: "grey"
        border.width: 1
    }
    icon.source: sortColumnIndex === columnIndex
        ? (sortOrder === Qt.AscendingOrder) ? "arrow-up-32.svg" : "arrow-down-32.svg"
        : ""
    icon.width: 16
    icon.height: 16
    onClicked: {
        if (sortColumnIndex !== columnIndex) {
            sortColumnIndex = columnIndex;
            sortOrder = Qt.AscendingOrder;
        } else {
            sortOrder = (sortOrder !== Qt.AscendingOrder)
               ? Qt.AscendingOrder
               : Qt.DescendingOrder
        }
    }
}

// MyTableRow.qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
RowLayout {
    width: ListView.view.width
    property int visibleIndex: DelegateModel.visibleIndex
    spacing: 0
    MyTableCell { text: city }
    MyTableCell { text: subcountry }
    MyTableCell { text: country }
}

// MyTableCell.qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
Frame {
    Layout.fillWidth: true
    Layout.preferredWidth: 100
    property alias text: label.text
    background: Rectangle {
        color: visibleIndex & 1 ? "#eee" : "#ccc"
        border.color: "#aaa"
        border.width: 0.5
    }
    Label {
        id: label
        width: parent.width
    }
}

// SortFilterDelegateModel.qml
import QtQuick
import QtQml.Models

DelegateModel {
    id: delegateModel
    property var filter: null
    property string sortRole: ""
    property var sortRoles: null
    property int sortOrder: Qt.AscendingOrder
    property var sortOrders: null
    property int sortCaseSensitivity: Qt.CaseInsensitive
    property int updateIndex: 0
    onFilterChanged: Qt.callLater(sort, 0)
    onSortRoleChanged: Qt.callLater(sort, 0)
    onSortRolesChanged: Qt.callLater(sort, 0)
    onSortOrderChanged: Qt.callLater(sort, 0)
    onSortOrdersChanged: Qt.callLater(sort, 0)
    onSortCaseSensitivityChanged: Qt.callLater(sort, 0)
    groups: [
        DelegateModelGroup {
            id: allItems
            name: "all"
            includeByDefault: true
            onCountChanged: {
                Qt.callLater(sort, ...(allItems.count === 0 ? [0] : []));
            }
        },
        DelegateModelGroup {
            id: visibleItems
            name: "visible"
        }
    ]
    filterOnGroup: "visible"

    function compareItems(a, b) {
        if (!sortRole && !sortRoles) return 0;
        let _sortRoles = sortRoles ?? [ sortRole ];
        let cmp = 0;
        for (let index = 0; index < _sortRoles.length; index++) {
            let _sortRole = _sortRoles[index];
            let _sortOrder = sortOrders ? sortOrders[index] : sortOrder;
            let valueA = a[_sortRole];
            let valueB = b[_sortRole];
            if (typeof(valueA) === 'number' && typeof(valueB) === 'number') {
                cmp = valueA - valueB;
            } else {
                valueA = valueA.toString();
                valueB = valueB.toString();
                cmp = sortCaseSensitivity === Qt.CaseInsensitive
                      ? valueA.toLowerCase().localeCompare(valueB.toLowerCase())
                      : valueA.localeCompare(valueB);
            }
            if (_sortOrder === Qt.DescendingOrder) cmp = -cmp;
            if (cmp) return cmp;
        }
        return 0;
    }

    function findInsertIndex(item, head, tail) {
        if (head >= count) return head;
        let cmp = compareItems(item, visibleItems.get(head).model);
        if (cmp <= 0) return head;
        cmp = compareItems(item, visibleItems.get(tail).model);
        if (cmp === 0) return tail;
        if (cmp > 0) return tail + 1;
        while (head + 1 < tail) {
            let mid = (head + tail) >> 1;
            cmp = compareItems(item, visibleItems.get(mid).model);
            if (cmp === 0) return mid;
            if (cmp > 0) head = mid; else tail = mid;
        }
        return tail;
    }

    function sort(index) {
        if (index !== undefined) updateIndex = index;
        if (updateIndex === 0) allItems.setGroups(0, allItems.count, [ "all" ] );
        for (let ts = Date.now(); updateIndex < allItems.count && Date.now() < ts + 50; updateIndex++) {
            let visible = !filter || filter(allItems.get(updateIndex).model);
            if (!visible) continue;
            allItems.setGroups(updateIndex, 1, [ "all", "visible" ]);
            if (!sortRole && !sortRoles) continue;
            let visibleIndex = visibleItems.count - 1;
            if (visibleIndex <= 0) continue;
            let newIndex = findInsertIndex(visibleItems.get(visibleIndex).model, 0, visibleIndex - 1);
            if (newIndex === visibleIndex) continue;
            visibleItems.move(visibleIndex, newIndex, 1);
        }
        if (updateIndex < allItems.count) Qt.callLater(sort)
    }

    Component.onCompleted: Qt.callLater(sort, 0)
}

// WorldCities.qml
import QtQuick

ListModel {
    property string cities: `Melbourne,Victoria,Australia
Sydney,NSW,Australia
Los Angeles,California,USA
Manhattan,New York,USA
Brooklyn,New York,USA
Queens,New York,USA
Paris,Paris Region,France
Ajaccio,Corsica,France`
    function reload() {
        clear();
        for (let cityinfo of cities.split(/\n/)) {
            let [city,subcountry,country] = cityinfo.split(/,/);
            append({city,subcountry,country});
        }
    }
    Component.onCompleted: reload()
}

// arrow-up-32.svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32"><path d="M12.354 10.354l-.707-.707L16.5 4.793l4.854 4.854-.707.707L17 6.707V27h-1V6.707z"/><path fill="none" d="M0 0h32v32H0z"/></svg>

// arrow-down-32.svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32"><path d="M16.5 27.207l-4.854-4.854.707-.707L16 25.293V5h1v20.293l3.646-3.646.707.707z"/><path fill="none" d="M0 0h32v32H0z"/></svg>
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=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)