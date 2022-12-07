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
                model: Countries { }
                filterRole: "country"
                //filterText: search.text
                filterRegExp: search.text ? new RegExp(search.text, "i") : null
                sortRole: "country"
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
                    }
                }
            }
            ScrollBar.vertical: ScrollBar {
                width: 20
                policy: ScrollBar.AlwaysOn
            }
        }
        Label { text: qsTr("%1 countries found").arg(sortFilterDelegateModel.count) }
        CheckBox { id: ascending; text: qsTr("Ascending"); checked: true }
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
        .map(value => ({ value, sort: Math.random() }))
        .sort((a, b) => a.sort - b.sort)
        .map(({ value }) => value);
        for (let country of list) {
            append({country});
        }
    }
    Component.onCompleted: reload()
}
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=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)