You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAL+HicnVVLc9s2EL7rV6zVC9nKjHWVQ3XGSt1k6jycatJDxgeIXFEYgwQDgrY1jf97F+BDBEmN7PKgB/bDt7vfPsjTXCoNt/q25NH9hDt/g5XMtJKi6J/fsL0sdTH5whKEfydAz4ZF94mSZRYv4CtGmmWJIBtEUki1gOkvGGOE0RSeLfyGF/qjjFHU183D6WrENceiPTKwPwSmmGni0lwLJK6PZbphvKE6jvtSZngadUWhMgryBdC/pLhnmp0Gvt/HqNiGxaehn1iSl+o0br1jh2yqz5UUZZpVxejoyLJoJ1URbLkQC8iZIqLWuMYnfc1RxJ0Ljfi6sTmWit+y/cNjvSOcKtGB5IJFuJOCkjb8C/hRrJU3Xe9zhEKmqHc8S2CHpLHfXjwkvNphdH8ln0ZCUviAqnC9aeti+rUyTR2bzNYyoc6jqw+8KJmwTRYoLFB7Y76N2N84PvZ8vyDpDuQ98mSnRzCp8b6Ab4dQen6aPDvBDuw1SW80mof8a1Sd4gXmF/wOEYRLiALbP4GWN/IR1YoV6PkBz2J8+rz13DsuyIezMITzOSwgK8UwqoIWwnWZRZrLbAEem21845DVDoWMmMCVTE3/eZvq1IdfwatLGkSm6hhTpNbJ3B+4oLQxYZq6/4PG9F39z8yE7QBL2SmlW9hmUJ4nkzdvuhUIfqSis9BSEdjjYtI46NYpVzJHpffwwFQrdauHzK7t0YpmMzE9d6sDSlvcEIvybNP5QxpXuQ7Z3x3DSUqzbPNiAd/bjJ34/zTmkYEiKiOm20cZS82KIZs7TTyLRBnj1f4dblkp+h3+PHud7wwfj/om26t8V4qNq1TmMX37/ztOGka+EXg01to+7fXanf2smuRzZsn74G1dXagXUndr14UJyGDvFt7F7HAa0atVz+C7LdLMynXnX3ZeBi31lqbbdNIHM+Qep9szWr0snoFmXHRd8i14xgLLECy/T3HpUmUWf9niBGqI0hxCp3Vr6q5YQUJJmbt+YJeWf+n4MhxvQ7g44ublLmwiI+Rh2GU3qCFm2UPAbzA/oB53nHZKpQoZ4O1AtEaQlMcUbYOsUMtll+t1ORHfULXjyRF8HGbzs1GFFgS02rDKNHRvHXblQLBeS1UD5fV756wZ6MDpHrdxTLrkuYWaXC98F1OLQbCzanzg5896kKxcA11aNmdY5q2s9FJpJqWZvzt6x1Rnd73OOeuWp00CHIxTLput6eT5eMpbJU3KI3fOu/1hoFoScDixVcIzuJiNsJzPewkQyVlovfouPJUP6Jlzmn1J+rQL4/k/mWZzGA==)

```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
Page {
    background: Rectangle { color: "#edecec" }
    ListModel {
        id: cities
        ListElement { title: "Mumbai" }
        ListElement { title: "Pune" }
        ListElement { title: "Bangalore" }
        ListElement { title: "Kolkata" }
        ListElement { title: "Hyderabad" }
        ListElement { title: "Nagpur" }
        ListElement { title: "Thane" }
    }
    ColumnLayout {
        anchors.fill: parent
        TextField {
            id: textField
            Layout.fillWidth: true
            placeholderText: qsTr("Type something here")
        }
        CheckBox {
            id: reverse
            text: "Reverse"
            onToggled: visualModel.reset()
        }
        ListView {
            Layout.fillWidth: true
            Layout.fillHeight: true
            model: VisualModel {
                id: visualModel
                model: cities
                filter: textField.text ? c => c.title.toLowerCase().indexOf(textField.text.toLowerCase()) !== -1 : null
                sortFunction: (a,b) => a.title.localeCompare(b.title) * (reverse.checked ? -1 : 1)
                delegate: ItemDelegate { text: title }
            }
        }
    }
}

// VisualModel.qml
import QtQml.Models
DelegateModel {
    property var filter: null
    onFilterChanged: Qt.callLater(reset)
    property var sortFunction: null
    onSortFunctionChanged: Qt.callLater(reset)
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
            onChanged: Qt.callLater(update)
        },
        DelegateModelGroup {
            id: visibleItems
            name: "visible"
        }
    ]
    filterOnGroup: "visible"
    function reset() {
        allItems.setGroups(0, allItems.count, ["all","new"]);
    }
    function findSortIndex(item, head, tail) {
        if (head >= count) return head;
        let cmp = sortFunction(item, visibleItems.get(head).model);
        if (cmp <= 0) return head;
        cmp = sortFunction(item, visibleItems.get(tail));
        if (cmp === 0) return tail;
        if (cmp > 0) return tail + 1;
        while (head + 1 < tail) {
            let mid = (head + tail) >> 1;
            cmp = sortFunction(item, visibleItems.get(mid).model);
            if (cmp === 0) return mid;
            if (cmp > 0) head = mid; else tail = mid;
        }
        return tail;
    }
    function update() {
        if (!newItems.count) return;
        let item = newItems.get(0);
        let visible = !filter || filter(item.model);
        newItems.setGroups(0, 1, visible ? ["all","visible"] : ["all"]);
        if (!sortFunction) return; 
        if (visibleItems.count <= 1) return;
        let from = visibleItems.count - 1;
        let to = findSortIndex(item.model, 0, visibleItems.count-1);
        if (to != from) visibleItems.move(from, to, 1);
    }
}
```
