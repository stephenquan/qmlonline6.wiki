```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts

Page {
    property list<var> countries: countriesFactory.getCountries()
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
            model: countries.filter( e => e.country.toLowerCase().indexOf(search.text.toLowerCase()) !== -1 )
            delegate: Frame {
                width: ListView.view.width - 20
                background: Rectangle {
                    color: index & 1 ? "#eee" : "#ccc"
                    border.color: "#aaa"
                }
                RowLayout {
                    width: parent.width
                    Text {
                        text: index + 1
                        color: "grey"
                    }
                    Text {
                        Layout.fillWidth: true
                        text: modelData.country
                    }
                    Text {
                        text: modelData.seq.toFixed(3)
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
            Button {
                text: qsTr("Sort By Name")
                onClicked: countries.sort((a,b) => a.country.localeCompare(b.country))
            }
            Button {
                text: qsTr("Sort By Seq")
                onClicked: countries.sort((a,b) => a.seq - b.seq)
            }
            Button { text: qsTr("Random"); onClicked: { countries.reload(); sortFilterDelegateModel.sort() } }
        }
    }
    Countries {
        id: countriesFactory
    }
}

// Countries.qml
import QtQuick

Item {
    function getCountries() {
        return `Afghanistan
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
        .split(/\n/)
        .map(value => ({ country:value, seq: Math.random() }))
        .sort((a, b) => a.seq - b.seq);
    }
}
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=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)