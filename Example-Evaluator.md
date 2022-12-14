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
    
    function calc() {
        let console = _console;
        try {
            console.clear();
            let val = eval(expr.text);
            if (val) {
                console.log(pretty(val));
            }
        } catch (err) {
            console.error(err.message);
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

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAALOXicpVZbb9s2FH73r+AYYJVah16zDQhkBEOabMiGZFmbInkohpWhaJsJRSokFUco/N93qJsl+gK0lWFJ5Dn8+PFcJbJcG4feu/eFYI8jMRiSM62c0dKG85e01IXrpp8yqZUUircT+MmwZPLkfj0E0aHTWj4Kh0f/0DlHX0YIrptcCncr+LIZ+4sqttDGkpmQMkE5NVy5TqiNgCF1QqsEeJBbbpxgVHYKZzrlv6fC9QD9JdIE8ZfcDCa73au97kTqFglypuA7tHLDZ9wYnl5wMV+4lhxZVEM0QUeDhTMwG5nRTMiy4ppL6mbaZERbdHJygvCS2gyjfddvCJ/zB3pboBuqLLrSSmOUIHymCzCEwYP9HH8BTp8ld8gWGTpBb9EbdAT/n+H/y3TEtLJaciL1PMKgAThjrxlPRyO/yC/BF1xKje60kSkmGXVsEU3quYi8jidxAFOD/HVz/Texzgg1F7MyyuIWMgVIOLk/NXXn1PGPIuORAn/7QRSPEV4skixLrMUhdFpBpy2UtA7APiFM81xykGBGjdHOv91TBT+M/p2OQI1YCL4ohAPBNq4w7dl+HlhSq49gy7MFVXOeVr6DEJOXQNlE8MbiTnvVC7xqsyCY29j7r+HyXfHntdrQG6jVLOp7nVclJMnLBahKr85Nj5IPk3PNigxCt04K0p9qoKrHrFDMpxqCyHeujJ6pjHtI3i3eKa7MuZ5V0mknFDMUuSrOX9XWfhUHdgHMwigEy6Zb7Fmv/8Gv1/cPnLld6wOHVhzfIIwiDA/nX2O8bYOvXt6zb2cYHw1RaJPG12CZ1u3r/Z0pg2O0UcokpybqWbCFA0oAxeERdd4K1LyxAueE8D4Jem4MANZmWcGZIOtRBJUuxGuxQKSNVyAZtxbKeRwaeDWCEJpM+llBoAkEHeRrG83oUth+u2BS5L1UyKD2Q8vwSlf+tcfe52DDvhN3ws6bUFq4Sq/sPMrsfMz0hkFrhehLIx47m/hCRpReRvEqsCkrjG8Pf6qUv4ADmS6UQ4fo7aat/B0I8TlgJegPQzPe23hZF4b27OTZ36pJQDv6qdO7p+xxbmAXOOsHSBioXpJveFBqkyBRcfoROgR0mAPOedVVDhhjeEumfNDL2gMBWEOs6YLVaCD3RXRLRNZYe2uev+p2BpbeEtLVIeCxIVoamnvnJtXm5A6Gpw66WfrO24Wa8tqcqnK54IbviP89xGtGe/qZs8OOtos5Pjg+Psa7ErAXFDcM0kG+o4Y8Nx86yXpuM0R6wZBrKVjZ0yancklLe6168OsyVteeHmKYLMPyFCz3tYUQAoFAM7sFhQwVprt3WWdgrUsetFBQinE8xvcSAhxvZ1BXpL0cQpVvZAGff2sOq/8BdvMeyw==)