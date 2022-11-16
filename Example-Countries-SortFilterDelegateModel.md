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
        let cmp = 0;
        if (typeof(valueA) === 'number' && typeof(valueB) === 'number') {
            cmp = valueA - valueB;
        } else {
            valueA = valueA.toString();
            valueB = valueB.toString();
            if (sortCaseSensitivity === Qt.CaseInsensitive)
                cmp = valueA.toLowerCase().localeCompare(valueB.toLowerCase());
            else
                cmp = valueA.localeCompare(valueB);
        }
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