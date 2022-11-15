```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts

Page {
    ColumnLayout {
        anchors.fill: parent
        TextField {
            id: search
            Layout.fillWidth: true
        }
        Frame {
            Layout.fillWidth: true
            Layout.fillHeight: true
            padding: 0
            ListView {
                anchors.fill: parent
                clip: true
                model: SortFilterDelegateModel {
                    id: sortFilterDelegateModel
                    model: USA_States { }
                    filter: search.text ? model => (model.state_capital + ", " + model.state_name).toLowerCase().indexOf(search.text.toLowerCase()) !== -1 : null
                    sortRoles: rolename.currentText === 'state_capital'
                       ? [ "state_capital", "state_name" ]
                       : [ "state_name", "state_capital" ]
                    sortOrder: ascending.checked ? Qt.AscendingOrder : Qt.DescendingOrder
                    delegate: Frame {
                        width: ListView.view.width - 20
                        property int visibleIndex: DelegateModel.visibleIndex
                        background: Rectangle {
                            color: visibleIndex & 1 ? "#eee" : "#ccc"
                        }
                        ItemDelegate {
                            width: parent.width
                            text: state_capital && rolename.currentText === 'state_capital'
                                    ? state_capital + ", " + state_name
                                    : state_name
                        }
                    }
                }
                ScrollBar.vertical: ScrollBar {
                    width: 20
                    policy: ScrollBar.AlwaysOn
                }
            }
        }
        Label { text: qsTr("%1 states found").arg(sortFilterDelegateModel.count) }
        Flow {
            Layout.fillWidth: true
            spacing: 10
            ComboBox {
                id: rolename
                model: [ "state_name", "state_capital" ]
                onCurrentIndexChanged: Qt.callLater(sortFilterDelegateModel.sort, 0)
            }
            CheckBox { id: ascending; text: qsTr("Ascending"); checked: true }
        }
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
            let _sortOrder = sortOrder // ? sortOrders[index] : sortOrder;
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
        for (let ts = Date.now(); updateIndex < allItems.count && Date.now() < ts + 21; updateIndex++) {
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

// USA_States.qml
import QtQuick

ListModel {
    property var usa: [
        ['AL','Alabama','Montgomery'], ['AK','Alaska','Juneau'],
        ['AZ','Arizona','Phoenix'], ['AR','Arkansas','Little Rock'],
        ['CA','California','Sacramento'], ['CO','Colorado','Denver'],
        ['CT','Connecticut','Hartford'], ['DE','Delaware','Dover'],
        ['DC','District of Columbia','District of Columbia'],
        ['FL','Florida','Tallahassee'],
        ['GA','Georgia','Atlanta'], ['HI','Hawaii','Honolulu'],
        ['ID','Idaho','Boise'], ['IL','Illinois','Springfield'],
        ['IN','Indiana','Indianapolis'], ['IA','Iowa','Des Moines'],
        ['KS','Kansas','Topeka'], ['KY','Kentucky','Frankfort'],
        ['LA','Louisiana','Baton Rouge'], ['ME','Maine','Augusta'],
        ['MD','Maryland','Annapolis'], ['MA','Massachusetts','Boston'],
        ['MI','Michigan','Lansing'], ['MN','Minnesota','St. Paul'],
        ['MS','Mississippi','Jackson'], ['MO','Missouri','Jefferson City'],
        ['MT','Montana','Helena'], ['NE','Nebraska','Lincoln'],
        ['NV','Nevada','Carson City'], ['NH','New Hampshire','Concord'],
        ['NJ','New Jersey','Trenton'], ['NM','New Mexico','Santa Fe'],
        ['NY','New York','Albany'], ['NC','North Carolina','Raleigh'],
        ['ND','North Dakota','Bismarck'], ['OH','Ohio','Columbus'],
        ['OK','Oklahoma','Oklahoma City'], ['OR','Oregon','Salem'],
        ['PA','Pennsylvania','Harrisburg'], ['RI','Rhode Island','Providence'],
        ['SC','South Carolina','Columbia'], ['SD','South Dakota','Pierre'],
        ['TN','Tennessee','Nashville'], ['TX','Texas','Austin'],
        ['UT','Utah','Salt Lake City'], ['VT','Vermont','Montpelier'],
        ['VA','Virginia','Richmond'], ['WA','Washington','Olympia'],
        ['WV','West Virginia','Charleston'], ['WI','Wisconsin','Madison'],
        ['WY','Wyoming','Cheyenne']
    ]
    function reload() {
        let state_abbrev,state_name,state_capital;
        for ([state_abbrev,state_name,state_capital] of usa) {
            append({state_abbrev, state_name, state_capital});
        }
    }
    Component.onCompleted: reload()
}
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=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)