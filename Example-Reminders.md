You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAQm3ictVdtb9s2EP7uX8F5bSMvtiSnL9jkbsWatmiBBlhfsH1oA4SWzhYRiVRJym6W+r/vTpJtSZacFcP4wRGl5x4eeXcPLyLNlLbsnX2Xi/B6IBpT91xJq1Vi2u/f8huVWzP4gy+B3Q5EFLAMHwcMx5yH10utcokv30NouVwmCGKhSpQO2HCeIGDINgU40yoDbW/YimtmkTpgL7gFV6q1MyoRPAFraRVWDQtfLfKsY2FhWLzd7L69V+vStxqeBpdhrLRxFyJJyFcN0jYArzRPoWVEo2Qr7P4SkY0DZnUOfbBMwwK0hqjCTn3/GONrEMvY9lCuhBHzBAIGkbBuGEN4DdEB6iMexu8aeIfrNCgyPMuUkDbFLRuCdwLLQ736JfB9tlb6ejD16TEFsEIuB9MpzfiKi4SjU4NHwUOfRSq0eKiDx/QtVilcdVIrSauex5gIgO68w83wJHmLYdYOZY2bZxFORgfGm0H/7P+J18P/EK+3wtg/Bax7InFnBm5HqiJImlHrxCEKlnhuAbu4eVE9Y5ltOsHPc2uV7HGNBiUKJVovYOu/Lo+g3EA5u9NmrnD1dGdUTu+0SrleCmmoinqxRVnwokw6g9LAUfYteGL6YbFagX4piTC6g1GESrpG5TrEtYextZkJPE/ztbsUNs7nuQGNEEsbDlXqvTRaeJj4IarWJBcTsjdeyg2WgVdOMpChSCYPz1yzWg6Pr7yuEvbsOCyuMvYu3Faca6LaNVTG0f+boDwoiNgzNnV9FjDffdxrVL8Q3lhIe5P08G2XApS/H0UKupbPlL8xcG2fA98npIYMp61IYlWBXvGkkOd9aulcSpS6FhjFC3N8SZsNiguK/dq+oUqHqPwvqHRbTnXW8SKXoRVYkIni0Sut0g9W49oOqfCoVaV4/bEEV/3ELmeNDwulmUNfLVOLQsBdkyXCOt5n6Y3aNFsqjVQWa8uGseM5n6PTUVD8fjanjvvTyBvNDszEgjk/6BGjdBYyh0MEEUdILFH+6HScDhbCxIhBETDwRlpHf5pe9uDSJu6sC0dexewpe4I7LYhjdsqmZ7OONIpcA/Y11qpx4nE69sd+z7oGaSJ3CZbSq3MTbpab2Lm1Y7NpfW4uGyaYjG0GWkIeOSa59/PsEbl54Ogu5gJp/Bn+eYo+JSCXNsbZ6Wlf2AHxgg6oZoDVm3wSp9NL12AJy2P7xiwGGeG+A7S4dO2YmfLJjBn0n0S9Ync5X173Tt3TepG4rZpoty9uUSSzGvO5wu5UktAqSc+434NGY9tjbAYDz6vdmO6XNGl1t9/bBNdbkUqWt72Au6Kf4mWz3Z0rlbCFkMLEO2H5jUEHqOrAdhjDHjwon5+28YWIszDYERN0+OPC90tF//Zty1Z+8Bf7Dwjj1exQr/ft9b6f/772eq50BHp3zdxAkqh1857RPBL54W2/NbGaS1MyN+12ffK2V+1Kvq7/C6pYVU3JPkg0KNFae/wXnWXZRNsu/8NWGeOKRVp/EH/vXafr9Gcsxemj1iZ6XCrXw7K9AGOwk3YMmxS5gUVZPY2OO9NZoJUOVPWXmnqlkpZQ1yy+oqAMh/vCJzlODSal35agPXwybApFSno7Sc2sY7tbOb7gNnYXiVIa6T26sWtqs70raiDDPPakjiESw+7jy6Zd3CJv2xFv2rKjd87JCepoOnIzHn2w2HE4Z2N24p+0lixh5hhMg821ZFf3bssj2ty7jTfBvduUfszmatYTnG20IxTfCOrHTUGIoAxCxf7FfNTO8NVOau5Phy421k4zyBPkGY2a0YxMB9F7SLko+6RuphZRw7g4h2O2Zme7GWz+AZkQRu8=)

```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
Page {
id: page
    background: Rectangle { color: "black" }
    property var tick: Date.now()
    palette {
        text: "white"
    }
        RowLayout {
            anchors.fill: parent
            Frame {
                Layout.fillWidth: true
                Layout.preferredWidth: 100
                Layout.fillHeight: true
                visible: edit.checked
                TextArea {
                    id: appointmentsText
                    text: `9:00 work
10:00 meeting
11:00 available
4:30 doctors
5:00 home`
                    onTextChanged: Qt.callLater(page.update)
                }
            }
            Frame {
                Layout.fillWidth: true
                Layout.preferredWidth: 300
                Layout.fillHeight: true
                ListView {
                    anchors.fill: parent
                    model: appointments
                    delegate: MyDelegate { }
                    Button {
                        id: edit
                        anchors.right: parent.right
                        anchors.bottom: parent.bottom
                        anchors.margins: 10
                        checkable: true
                        checked: false
                        hoverEnabled: true
                        icon.source: "https://raw.githubusercontent.com/Esri/calcite-ui-icons/master/icons/pencil-32.svg"
                        icon.width: 32
                        icon.height: 32
                        icon.color: "white"
                        opacity: hovered ? 1.0 : 0.5
                        background: Item { }
                    }
                }
            }
    }
    Timer {
        id: heartBeat
        repeat: true
        interval: 1000
        running: true
        onTriggered: tick = Date.now()
    }
    ListModel {
        id: appointments
        function loadFromString(text) {
            let l = [ ];
            for (let t of text.split(/\n/)) {
                let r = t.match(/(\d+):(\d+)\s+(.*)/);
                if (!r) continue;
                let d = new Date();
                let h = parseInt(r[1]);
                let m = parseInt(r[2]);
                if (h < 6) { h = h + 12; }
                d.setHours(h,m,0,0);
                let s = d.getTime();
                l.push({t,s});
            }
            clear();
            let n = new Date();
            n.setHours(24,0,0,0);
            for (let i = 0; i < l.length; i++) {
                let e = i + 1 < l.length ? l[i+1].s : n.getTime();
                append({t:l[i].t, s:l[i].s, e});
            }
        }
    }
    function update() {
        appointments.loadFromString(appointmentsText.text);
    }
    Component.onCompleted: Qt.callLater(update)
}

// MyDelegate.qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
Frame {
    width: ListView.view.width
    property bool finished: tick > e
    property bool meeting: tick > s && tick < e
    property color c: finished && "#f00"
    || meeting && "#0f0"
    || "#fa0"
    background: Item {
        Rectangle {
            anchors.fill: parent
            border.color: "yellow"
            radius: 10
            color: "transparent"
            visible: meeting
        }
    }
    RowLayout {
        width: parent.width
        Text {
            Layout.fillWidth: true
            text: t
            color: c
            font.pointSize: meeting ? 18 : 14
        }
        Text {
            text: getMessage(s - tick, e - tick)
            color: c
        }
    }
    function getTimeString(ms) {
        let prefix = "";
        if (ms < 0) {
            prefix = "-";
            ms = -ms;
        }
        let s = Math.floor(ms/1000);
        let m = Math.floor(s / 60);
        s = s % 60;
        let h = Math.floor(m / 60);
        m = m % 60;
        m = ('' + m).padStart(2, '0');
        s = ('' + s).padStart(2, '0');
        return `${prefix}${h}:${m}:${s}`;
    }
    function getMessage(ds, de) {
        if (de < 0) return qsTr("Finished: %1".arg(getTimeString(-de)));
        if (ds < 0) return qsTr("Remaining: %1".arg(getTimeString(de)));
        return qsTr("Starting: %1".arg(getTimeString(ds)));
    }
}
```