```
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
import qmlonline
import "qrc:/qt5-qml-toolkit"
Page {
    SplitView {
        anchors.fill: parent
        orientation: Qt.Vertical
        CodeEdit {
            id: expr
            SplitView.fillWidth: true
            SplitView.preferredHeight: parent.height / 2
            font.family: Qt.platform.os === "wasm"                             ? "DejaVu Sans Mono" : "Courier"
            text: `let sum = 1 + 2 + 3 + 4;
console.log("sum: ", sum);

let m = "Hello World".match(/Hello (.*)/);
console.log("m: ", JSON.stringify(m));

let d = Qt.formatDateTime(new Date(), "hh:mm:ss");
console.log("d: ", d);

let lst = [ "apple", "carrot", "banana" ];
lst.sort();
console.log("lst: ", JSON.stringify(lst));
`
            onTextChanged: Qt.callLater(calc)
        }
        ConsoleView {
            id: _console
            SplitView.fillWidth: true
            SplitView.fillHeight: true
        }
    }
    
    SyntaxHighlighter {
        textDocument: expr.textDocument
    }

    function pretty(val) {
        let t = typeof(val);
        if (t === 'string') {
            return val;
        }
        if (t !== 'object') {
            return JSON.stringify(val) + " (" + t + ")";
        }
        return JSON.stringify(val) + " (" + t + ")";
    }

    function showError(err) {
        let console = _console;
        console.error("Error: " + err.fileName + ": " + err.lineNumber + ": " + err.message);
    }
    
    function showValue(val) {
        let console = _console;
        if (val === undefined) return;
        if (typeof(val) === 'object') {
            if (val instanceof Promise) {
                val.then(r => showValue(r))
                       .catch( err => showError(err) );
                return;
            }
        }
        console.log(pretty(val));
    }

    function calc() {
        let console = _console;
        try {
            console.clear();
            let val = eval(expr.text);
            showValue(val);
        } catch (err) {
            showError(err);
        }
    }
}

// ConsoleView.qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts

ListView {
    clip: true
    model: ListModel {
        id: consoleListModel
        function appendMsg(msg,col) {
            append({msg,col,ts:Date.now()});
            currentIndex = count - 1;
        }
    }
    delegate: Frame {
        width: ListView.view.width - 20
        background: Rectangle {
            color: index & 1 ? "#eee" : "#ccc"
        }
        RowLayout {
            width: parent.width
            Text {
                Layout.fillWidth: true
                text: msg
                color: col
                wrapMode: Text.WrapAtWordBoundaryOrAnywhere
            }
            Text {
                text: Qt.formatDateTime(new Date(ts), "hh:mm:ss")
                color: "#888"
            }
        }
    }
    ScrollBar.vertical: ScrollBar {
        width: 20
        policy: ScrollBar.AlwaysOn
    }
    function clear() {
        consoleListModel.clear();
    }
    function log(...params) {
        console.log(...params);
        consoleListModel.appendMsg(params.join(" "),"black");
    }
    function error(...params) {
        console.error(...params);
        consoleListModel.appendMsg(params.join(" "),"red");
    }
}
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAANEXicpVZtb9s2EP7uX8ExwCqtCb1mGxDIyIY0bZENeWmbIvkwDCtD0RYTilRIKo5Q+L/vqDdLtBMsGw1LInl3fHj33JEiL7Rx6JP7VAp2NxGjLjnWyhktbTh+Sitdun74PpdaSaF4N4DvDUum9+6XPZjac1rLO+Hw5CNdcPRtgqBdFlK4K8GXbd83qlimjSVzIWWCCmq4cv2kNgK61AmtEsBBrrhxglHZCxzrlL9PhRsY9E2kCeKPhRkN9qvXa12L1GUJcqbkT0gVhs+5MTw94WKRuQ4cyeoumqL9keIc3EbmNBeyqrEWkrq5NjnRFh0eHiK8pDbH6Ln2G8Lv+C29KtElVRadaaUxShA+1iU4wuDReo4/AqavkjtkyxwdojfoNdqH/0/w/3k2YVpZLTmRehFhkAA7u14ynk0mXsmr4BMupUbX2sgUk5w6lkXTZiwiP8TTODDTGPnj8uKcWGeEWoh5FeVxZzIFk7Bzv2vq3lHHv4icRwri7TtRvItwliV5nliLQ9NpbTrtTEnrwNifCNOikBxmMKPGaOe/bqiCH0Z/zSYgRiyQLwrNwcQ2rDDs0X4deVKrL+DL44yqBU/r2AHF5ClANhF8sbiXXg2IVy8WkLnj3t8tlv/FPy/VUW8k1qBonk1eVZAkjycgKr04NwNInibvNCtzoG6TFGQ41JqqX/NSMZ9qCJjvXBU9UBkPLPmw+KC4quB6Xs/O+kkxR5Gref6q8farOPAL2CyNQqA22+LPRv87r69vbjlzT+kHAa0xvkYYRRhezn/GeNsCL1YPnWIzvXwPFDQRFIXQL228wTtd6NcYOl7yWhnXNoCbsBaM+Cjzc5pzv/R61NfV8zK/gVCOxnNuLdTTeBZSYATzisqSbwvfczB9BECljmGpUj4HCGnc+i0I9JoBTcifCFlnUijroM6DDvpodC4sDyV9A0niMq4igw5/HezDxPGGbNsgUX3J8q7pdAYhGtBzzILx+GoLW4a1ZJAN8XZq+CIRvcTXzlSBA7oFmeTURAFyb64ODeLwivokDsTGoR8kAardhELidjprl4WJs5rAVqfTYbUjcLgHN4OXXiAmp8IOrwFMimJQ4nI40+Eq4IXO/OcAsa+traf66X6yDwccGVylZ3YR5Xaxy7QMN90IRN/a6V1nE39AEaWXUbwKvMpK44/93yElHiECTJfKoT30ZtNX/gmA+AJsJeiD8Vm9XnjZFPxu7+TBP+pBsLb/Yy93Q9ndwsAqsNfPkFVwKkm+wRbpa4ioMX0PJz/cHHY45/VtYYcxhrdw+rNeNhEIjLXA2ttN3RvN+8NxS7o2tp49y3xrring6Y2ZdhPw2phaGlr44Cb14uQaukcObinpW+8XaqoLc6SqZcbNeMHVvwHeIHrmnuLs+KbyFHK8c3BwgJ8AMCTFJYN0kG+pIQ/tBTZZj21SZECGQkvBqoE0OZJLWtkLNTC/rkNN8RhYDJNlXF8CdV/sCCFABJrbLVbIWGDjhFuvss7ARpbcaqHgiMXxLr6RQHC8HUFzRD6LIRT5jyjgWr/GsPoHEoqg2Q==)