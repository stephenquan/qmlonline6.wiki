You can [Try Evaluator Online!](https://stephenquan.github.io/qmlonline/?zcode=AAANDHicpVZtT+Q2EP6+v8I1Ui/pgbdHWwllRSsOONGKl7vjBB+qqmcc767BsYPtsESn/e8d520T7y4qrRGbZDxvnnlmxiLLtXHok/tUCPYwEoNPcqyVM1rakH5OS124jvyYSa2kULwl4EfDkvGj+2UPtvac1vJBODz6SGccfRshWE44yROET5+oLKjTBlfk61wKdyP4omHziyo218aSqZAyQTk1XLluUxsBn9QJrRJwj9xw4wSjsmM41ik/TYXrKfRLpAniz7kZEDvrla1bkbp5gpwp+Bau3PApN4anZ1zM5q51jsyrTzRG+wPBKUSTTGkmZFn5mkvqptpkRFt0eHiI8ILaDKPfED7h9/SmQNdUWXShlcYIQnWsCzhsE6h2Of4Mdr9K7pAtMnSI3qG3aB/+f4L/nycjppXVkhOpZxEGDtCz6znjyWjkhbwIPuNSanSrjUwxyahj82hc0yLyQzyOAzW1kj+ury6JdUaomZiWURa3KlNQCafzJ6PuhDr+RWQ8UpBT/xHFuwjP50mWJdbiUHVaqU5bVdI6UPYnwjTPJYcdzKgx2vm3O6rgD6O/JiNgIxZwF4XqYGOTr0D23n4dRFKrLxDL4zlVM55W+QEYyXNw2UTwxuKOe9kDV2UsAGyLr78bX/4XxjxXC68BW+1F/VvXTgmF8HwGrNKzc9NzycPkRLMiA3jWwCd9UqOqekwLxXw5IUC3c2UEBRr3NPm0+KS4Mud6Wu1Ouk0xRZGrsPymjvabOIgL6CyMQiA22RDPWv47L6/v7jlz2+SDhFY+vkUYRRgezr/GeJOBV4uHQbFzvTgFCJoICj+MS5NviE6b+pUPLS55JYwrHYBNsAUUn2V+STPuTa+ovqVeFtkdpHJAz7i10ErjSQiBgZs30Fn5pvS95KbPAIhUOSxUyqfgQho3cQsSvUJAnfItKWtVCmUd9HKQQR+NzoTlIadfwEncnKvIoMNfe+cwcbzG2ywoVN+yfGhamV6KevAcomBIX25AS7+X9Koh3gwN3ySi18TamTIIQGuQSU5NFHju1VWpQRweUVfEAdsw9b0iQFWYUAjcVmYVsrBwliM46njc73YE5npwKXjt3WF0Lmx/1DMp8l6Ly2Buw7j3TBf+teex761NpLrtbrNLB4wMrtILO4syO9tlWoaHrhmib832rrOJH1BE6UUUL4OossL40f47lMQzZIDpQjm0h96tx8r/gkN8BroS9MH4ql4ZXtQNvz07efI/FRG07f/Y8d1R9jAzYAXO+hmqCqaS5Gtokb6HiMqn72Hyw81hh3Ne3RZ2GGN4A6Y/60WdgUBZ41hzg6m+Bvt+OG4o11rXi7PMr/qaApFe22kOAY+1rYWhuU9uUhknt/B55OCWkr73caGmvDJHqlzMuRkaXP4bx2uPXrinODu8qWzzHO8cHBzgLQ70QXHNoBzke2rIU3NJTVa0dYj0wJBrKVjZ4yZHckFLe6V66ld9qG4ePY1hsQz7SyDumx0hBIBAM7tBCxkyrE24lZVVBda85F4LBSMWx7v4TgLA8WYP6hH5og8hy3/0Aq7uKx+W/wA+SqRW)

```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
import qmlonline
import "qrc:/qt5-qml-toolkit"
Page {
    title: "Evaluator"
    SplitView {
        anchors.fill: parent
        orientation: Qt.Vertical
        CodeEdit {
            id: expr
            SplitView.fillWidth: true
            SplitView.preferredHeight: parent.height / 2
            font.family: Qt.platform.os === "wasm" ? "DejaVu Sans Mono" : "Courier"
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