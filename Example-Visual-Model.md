You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAHWnicnVVRT9swEH7vrzi6l0TqArwWdUiUMaaVAVPFHhAPrnNNLBw7ODZQjf73XZwmJFlRYX5IG9933919d3ZElmtj4dpeO8HvB6LzGk21skbLor8/YyvtbDG4YgnCnwHQWjB+nxjtVDyGX8gtU4kkG3AttRnD8BPGyJEPYe3hM1HYCx2j3LiXS5ArF1Zg0WyVsK8SM1SWuKywEonrwmULJmqqt3FXTuFu1AmlyijJd0B/aHnPLNsNPF/FaNiCxbuhP1mSO7MbN0/ZazXVc6qly1TVjJaOTPFUmyJaCinHkDNDRI1xjs/2TKCMWw61+La2dSwVv2f7LWKbEs447EByyTimWlLRJf8YHoq5CYbzVY5Q6AxtKlQCKZLGYePYLfhG4FMvpXcEbkHOUSSp3YLJyjEbw40oHJP9meuBeuNXL+K3aFoCReU/OAYOky/AI9+jyOqZfkIzZQUGYSRUjM+Xy6Dr0wWFsDeZwOdDGINyUv4Tl3LChFlq/3eL2enmrRwKr7IP29Kxq2o9KevBYH+/XX70kMnWic5k5LeLQR2gLVJudI7GruCRmUaHJlmtzvzWlIYzQRqhaxtxJuWMWExgsEBbNby8GvJiDLdNep1g30rzlokkqrLybkcUy8oDQbZh10Fx6WI8WZ3ikjnZn4X16GOxFT69GZtsH4pdabVdJZfH9Bv+d56PohALiW/murEPe4Nx559VRy+VJ++Dl05xK7QC38ggbN8xm8ZEZPC+RXAwet3l9CGwI7j1TRp5ue7Co9bV1VBX1Xe4xRKCvVr9iiqkFKwz6qgBSbQgCACTplFRQkkehF3MpiCC7VW1wsvLpuqg9I/8yW85NWydyg5HDdNxU1Yt1h2d32rvtcj1XxUKH88=)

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
        ListView {
            Layout.fillWidth: true
            Layout.fillHeight: true
            model: VisualModel {
                model: cities
                filter: textField.text ? c => c.title.toLowerCase().indexOf(textField.text.toLowerCase()) !== -1 : null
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
    function update() {
        if (!newItems.count) return;
        let item = newItems.get(0);
        let visible = !filter || filter(item.model);
        newItems.setGroups(0, 1, visible ? ["all","visible"] : ["all"]);
    }
}
```
