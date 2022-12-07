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
    
    Component.onCompleted: Qt.callLater(sort)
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