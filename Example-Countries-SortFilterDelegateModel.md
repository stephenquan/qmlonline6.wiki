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
            let m = allItems.get(i).model;
            let v = true;
            if (filterRole) {
                let t = m[filterRole].toString();
                if (filterCaseSensitivity === Qt.CaseInsensitive) t = t.toLowerCase();
                if (filterText) {
                    let ft = filterCaseSensitivity === Qt.CaseInsensitive ? filterText.toLowerCase() : filterText;
                    v = v && t.indexOf(ft) !== -1;
                }
                if (filterRegExp) {
                    v = v && t.match(filterRegExp) !== null;
                }
            }
            if (!v) continue;
            allItems.setGroups(i, 1, [ "all", "visible" ]);
        }
        let l = [ ];
        for (let i = 0; i < visibleItems.count; i++) l.push(visibleItems.get(i));
        l.sort( function (a, b) {
            let [av, bv] = [a.model[sortRole], b.model[sortRole]];
            let cmp = typeof(av) === 'number' && typeof(bv) === 'number'
                ? av - bv
                : sortCaseSensitivity === Qt.CaseInsensitive
                      ? av.toString().toLowerCase().localeCompare(bv.toString().toLowerCase())
                      : av.toString().localeCompare(bv.toString());
            return sortOrder === Qt.DescendingOrder ? -cmp : cmp;
        } );
        for (let i = 0; i < l.length; i++) {
            if (l[i].visibleIndex === i) continue;
            visibleItems.move(l[i].visibleIndex, i);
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