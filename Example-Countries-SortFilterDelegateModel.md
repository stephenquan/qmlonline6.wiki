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
            text: "ada"
        }
        ListView {
            Layout.fillWidth: true
            Layout.fillHeight: true
            clip: true
            model: SortFilterDelegateModel {
                id: sortFilterDelegateModel
                model: Countries { id: countries }
                filterRole: "country"
                //filterText: search.text
                filterRegExp: search.text ? new RegExp(search.text, "i") : null
                sortRole: roleComboBox.currentText
                sortOrder: ascending.checked ? Qt.AscendingOrder : Qt.DescendingOrder
                delegate: Frame {
                    width: ListView.view.width - 20
                    property int visibleIndex: DelegateModel.visibleIndex
                    background: Rectangle {
                        color: visibleIndex & 1 ? "#eee" : "#ccc"
                        border.color: "#aaa"
                    }
                    RowLayout {
                        width: parent.width
                        Text {
                            text: visibleIndex + 1
                            color: "grey"
                        }
                        Text {
                            Layout.fillWidth: true
                            text: country
                        }
                        Text {
                            text: seq.toFixed(3)
                        }
                    }
                }
            }
            ScrollBar.vertical: ScrollBar {
                width: 20
                policy: ScrollBar.AlwaysOn
            }
        }
        Label { text: qsTr("%1 countries found").arg(sortFilterDelegateModel.count) }
        RowLayout {
            Layout.fillWidth: true
            CheckBox { id: ascending; text: qsTr("Ascending"); checked: true }
            ComboBox { id: roleComboBox; model: ["country","seq" ] }
            Button { text: qsTr("Random"); onClicked: { countries.reload(); sortFilterDelegateModel.sort() } }
        }
    }
}

// SortFilterDelegateModel.qml
import QtQuick
import QtQml.Models

DelegateModel {
    id: delegateModel
    property string filterRole: ""
    property var filterText: null
    property var filterRegExp: null
    property int filterCaseSensitivity: Qt.CaseInsensitive
    property string sortRole: ""
    property int sortOrder: Qt.AscendingOrder
    property int sortCaseSensitivity: Qt.CaseInsensitive
    onFilterRoleChanged: Qt.callLater(sort)
    onFilterTextChanged: Qt.callLater(sort)
    onFilterRegExpChanged: Qt.callLater(sort)
    onSortRoleChanged: Qt.callLater(sort)
    onSortOrderChanged: Qt.callLater(sort)
    onSortCaseSensitivityChanged: Qt.callLater(sort)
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
            onChanged: Qt.callLater(incrementalSort)
        },
        DelegateModelGroup {
            id: visibleItems
            name: "visible"
        }
    ]
    filterOnGroup: "visible"
    function compareItems(a, b) {
        let [av,bv] = [a[sortRole],b[sortRole]];
        let cmp = typeof(av) === 'number' && typeof(bv) === 'number'
        ? av - bv
        : sortCaseSensitivity === Qt.CaseInsensitive
        ? av.toLowerCase().localeCompare(bv.toLowerCase())
        : av.localeCompare(bv);
        return sortOrder === Qt.DescendingOrder ? -cmp : cmp;
        
    }
    function findInsertIndex(item, head, tail) {
        if (head >= visibleItems.count) return head;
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
    function incrementalSort() {
        if (!newItems.count) return; 
        let ts = Date.now();
        while (newItems.count > 0 && Date.now() < ts + 50) {
            let item = newItems.get(0);
            let v = true;
            if (filterRole) {
                let t = item.model[filterRole].toString();
                if (filterCaseSensitivity === Qt.CaseInsensitive) t = t.toLowerCase();
                if (filterText) {
                    let ft = filterCaseSensitivity === Qt.CaseInsensitive ? filterText.toLowerCase() : filterText;
                    v = v && t.indexOf(ft) !== -1;
                }
                if (filterRegExp) {
                    v = v && t.match(filterRegExp) !== null;
                }
            }
            let newIndex = -1;
            if (v && sortRole) newIndex = findInsertIndex(item.model, 0, visibleItems.count - 1);
            newItems.setGroups(0, v ? ["all", "visible"] : ["all"]);
            if (!v) continue;
            if (!sortRole) continue;
            if (item.visibleIndex === newIndex) continue;
            visibleItems.move(item.visibleIndex, newIndex, 1);
        }
    }
    function sort() {
        allItems.setGroups(0, allItems.count, ["all","new"]);
        Qt.callLater(incrementalSort);
    }
}

// Countries.qml
import QtQuick

ListModel {
    property string countries: `Afghanistan
Albania
Algeria
Andorra
Angola
Antigua & Deps
Argentina
Armenia
Australia
Austria
Azerbaijan
Bahamas
Bahrain
Bangladesh
Barbados
Belarus
Belgium
Belize
Benin
Bhutan
Bolivia
Bosnia Herzegovina
Botswana
Brazil
Brunei
Bulgaria
Burkina
Burundi
Cambodia
Cameroon
Canada
Cape Verde
Central African Rep
Chad
Chile
China
Colombia
Comoros
Congo
Congo {Democratic Rep}
Costa Rica
Croatia
Cuba
Cyprus
Czech Republic
Denmark
Djibouti
Dominica
Dominican Republic
East Timor
Ecuador
Egypt
El Salvador
Equatorial Guinea
Eritrea
Estonia
Ethiopia
Fiji
Finland
France
Gabon
Gambia
Georgia
Germany
Ghana
Greece
Grenada
Guatemala
Guinea
Guinea-Bissau
Guyana
Haiti
Honduras
Hungary
Iceland
India
Indonesia
Iran
Iraq
Ireland {Republic}
Israel
Italy
Ivory Coast
Jamaica
Japan
Jordan
Kazakhstan
Kenya
Kiribati
Korea North
Korea South
Kosovo
Kuwait
Kyrgyzstan
Laos
Latvia
Lebanon
Lesotho
Liberia
Libya
Liechtenstein
Lithuania
Luxembourg
Macedonia
Madagascar
Malawi
Malaysia
Maldives
Mali
Malta
Marshall Islands
Mauritania
Mauritius
Mexico
Micronesia
Moldova
Monaco
Mongolia
Montenegro
Morocco
Mozambique
Myanmar, {Burma}
Namibia
Nauru
Nepal
Netherlands
New Zealand
Nicaragua
Niger
Nigeria
Norway
Oman
Pakistan
Palau
Panama
Papua New Guinea
Paraguay
Peru
Philippines
Poland
Portugal
Qatar
Romania
Russian Federation
Rwanda
St Kitts & Nevis
St Lucia
Saint Vincent & the Grenadines
Samoa
San Marino
Sao Tome & Principe
Saudi Arabia
Senegal
Serbia
Seychelles
Sierra Leone
Singapore
Slovakia
Slovenia
Solomon Islands
Somalia
South Africa
South Sudan
Spain
Sri Lanka
Sudan
Suriname
Swaziland
Sweden
Switzerland
Syria
Taiwan
Tajikistan
Tanzania
Thailand
Togo
Tonga
Trinidad & Tobago
Tunisia
Turkey
Turkmenistan
Tuvalu
Uganda
Ukraine
United Arab Emirates
United Kingdom
United States
Uruguay
Uzbekistan
Vanuatu
Vatican City
Venezuela
Vietnam
Yemen
Zambia
Zimbabwe`
    function reload() {
        clear();
        let list = countries.split(/\n/)
        .map(value => ({ country:value, seq: Math.random() }))
        .sort((a, b) => a.seq - b.seq);
        for (let item of list) {
            append(item);
        }
    }
    Component.onCompleted: reload()
}
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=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)