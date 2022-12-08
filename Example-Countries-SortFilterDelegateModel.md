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
        ListView {
            Layout.preferredWidth: 400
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
            onChanged: Qt.callLater(sort)
        },
        DelegateModelGroup {
            id: visibleItems
            name: "visible"
        }
    ]
    filterOnGroup: "visible"
    function sort() {
        allItems.setGroups(0, allItems.count, [ "all" ] );
        for (let i = 0; i < allItems.count; i++) {
            let itemModel = allItems.get(i).model;
            let visible = true;
            if (filterRole) {
                let itemText = itemModel[filterRole];
                if (filterCaseSensitivity === Qt.CaseInsensitive) {
                    itemText = itemText.toLowerCase();
                }
                if (filterText) {
                    let _filterText = filterText;
                    if (filterCaseSensitivity === Qt.CaseInsensitive) {
                        _filterText = _filterText.toLowerCase();
                    }
                    visible = visible && itemText.indexOf(_filterText) !== -1;
                }
                if (filterRegExp) {
                    visible = visible && itemText.match(filterRegExp) !== null;
                }
            }
            if (!visible) continue;
            allItems.setGroups(i, 1, [ "all", "visible" ]);
        }
        let list = [ ];
        for (let i = 0; i < visibleItems.count; i++) {
            list.push(visibleItems.get(i));
        }
        list.sort( function (a, b) {
            let aValue = a.model[sortRole];
            let bValue = b.model[sortRole];
            let cmp = 0;
            if (typeof(aValue) === 'number' && typeof(bValue) === 'number') {
                cmp = aValue - bValue;
            } else {
                aValue = aValue.toString();
                bValue = bValue.toString();
                cmp = sortCaseSensitivity === Qt.CaseInsensitive
                      ? aValue.toLowerCase().localeCompare(bValue.toLowerCase())
                      : aValue.localeCompare(bValue);
            }
            if (sortOrder === Qt.DescendingOrder) cmp = -cmp;
            return cmp;
        } );
        for (let i = 0; i < list.length; i++) {
            let item = list[i];
            if (item.visibleIndex === i) continue;
            visibleItems.move(item.visibleIndex, i);
        }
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