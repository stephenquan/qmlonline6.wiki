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
            console.error("Error: " + err.fileName + ": " + err.lineNumber + ": " + err.message);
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

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAALc3icpVZtb9s2EP7uX8ExwCq1Dr1mKxDICIY06ZANeVmbIvkwFCtN0TYTilRIKo5Q+L/vKFmyRL8AXWVYEo/Hh8e75+4kslwbhz66j4VgjwPRG5IzrZzR0obyS1rqwrXip0xqJYXijQA/GZaMnty7Q5g6dFrLR+Hw4G864+jbAMF1m0vh7gRfrMb+oorNtbFkKqRMUE4NV66d1EbAkDqhVQJ2kDtunGBUtgpnOuUfUuE6gP4SaYL4S256wnb3aq97kbp5gpwp+A6t3PApN4anF1zM5q4xjsyrIRqho97CKbiNTGkmZFnZmkvqptpkRFt0cnKC8ILaDKN91+8In/MHelegW6osutJKY5QgfKYLcITBvf0cfwGbvkrukC0ydILeojfoCP6/wv+38YBpZbXkROpZhEEDcIZeMx4PBn6RX4IvuJQa3WsjU0wy6tg8GtWyiLyOR3EAU4P8dXtzTawzQs3EtIyyuIFMARJO7k9N3Tl1/LPIeKQg3n4QxUOE5/MkyxJrcQidVtBpAyWtA7B/EKZ5LjnMYEaN0c6/TaiCH0ZfxgNQIxbIF4VwMLHNVhB7a7/2PKnVZ/Dl2ZyqGU+r2AHF5CWYbCJ4Y3GrvewQr9osIHPDvX9XtvwQ/7xWQ72eWm1Ffa/zqoQkebkAVenVuemY5GlyrlmRAXXrpCBd0QqqekwLxXyqIWC+c2X0TGXcQfJh8UFxZc71tJodt5NiiiJX8fxV7e1XceAXwCyMQrBsvMWf9fqf/Ho9eeDM7VofBLSy8Q3CKMLwcP41xts2+O7lHf+2jvFsiEKfrGINnmnCvt7fmTI4RsNSJjk1UceDDRyYBFAcHlEbrUDNOysITgjvk6ATxgBg7ZYlnAmyHkVQ6UK8BgumtInwB/+ApAIngcTTk1/TjHufraW+IVwX2QQ42JNn3FpoBHEYmuUAyDcadfOJQPsIes/3tqjBpbDdRsOkyDtJlEHXgGbjla78a+fcPntX526n28mWB1CUuEqv7CzK7GzI9EYoaoXo22p66GziSyBRehHFyyAarDC+sfypUv4CoWe6UA4dorebvvJ3MIjPACtBfxjv/vXGi7qkNGcnz/5WCQHt6JdWb0LZ48zALnDWT5BqUPck34i99MEWlU0/Q2+B3nTAOa/60QFjDG/JsU96UUcgAFsZtuqf1ag378vvFi7XWHurpb/qRgie3pIM1SHgsTG1MDT3wU2qzck9DE8d9MH0vfcLNeWNOVXlYs4N35E5ewyvLdrTCZ3t98JdluOD4+NjvCt1O6S4ZZAO8j015Hn1iZSsZZsU6ZAh11KwsqNNTuWClvZGdeDXBbCuWh3EMFn6hS1Y7qsSIQSIQDO7BYX0Fca7d1lnYK1LHrRQUMRxPMQTCQTH2y2oa9leG0KV/2kFfDiubVj+BzGmLuY=)