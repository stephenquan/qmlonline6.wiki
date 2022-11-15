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
            onTextChanged: Qt.callLater(sortFilterDelegateModel.sort)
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
                    model: Countries { }
                    filter: search.text ? model => model.country.toLowerCase().indexOf(search.text.toLowerCase()) !== -1 : null
                    sortRole: "country"
                    sortOrder: ascending.checked ? Qt.AscendingOrder : Qt.DescendingOrder
                    delegate: Frame {
                        width: ListView.view.width - 20
                        property int visibleIndex: DelegateModel.visibleIndex
                        background: Rectangle {
                            color: visibleIndex & 1 ? "#eee" : "#ccc"
                        }
                        ItemDelegate {
                            width: parent.width
                            text: country
                        }
                    }
                }
                ScrollBar.vertical: ScrollBar {
                    width: 20
                    policy: ScrollBar.AlwaysOn
                }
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
    property var filter: null
    property var sortRole: ""
    property int sortOrder: Qt.AscendingOrder
    property int sortCaseSensitivity: Qt.CaseInsensitive
    onFilterChanged: Qt.callLater(sort)
    onSortRoleChanged: Qt.callLater(sort)
    onSortOrderChanged: Qt.callLater(sort)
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

    function compareItems(a, b) {
        if (!sortRole) return 0;
        let valueA = a[sortRole];
        let valueB = b[sortRole];
        let cmp = valueA.localeCompare(valueB);
        if (sortOrder === Qt.DescendingOrder) cmp = -cmp;
        return cmp;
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

    function sort() {
        allItems.setGroups(0, allItems.count, [ "all" ] );
        for (let index = 0; index < allItems.count; index++) {
            let visible = !filter || filter(allItems.get(index).model);
            if (!visible) continue;
            allItems.setGroups(index, 1, [ "all", "visible" ]);
            if (!sortRole) continue;
            let visibleIndex = visibleItems.count - 1;
            if (visibleIndex <= 0) continue;
            let newIndex = findInsertIndex(visibleItems.get(visibleIndex).model, 0, visibleIndex - 1);
            if (newIndex === visibleIndex) continue;
            visibleItems.move(visibleIndex, newIndex, 1);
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
        for (let country of countries.split(/\n/)) {
            append({country});
        }
    }
    Component.onCompleted: reload()
}
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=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)