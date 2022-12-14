```
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
Page {
    SplitView {
         anchors.fill: parent
         orientation: Qt.Vertical
         TextEdit {
             id: expr
             SplitView.fillWidth: true
             SplitView.preferredHeight: parent.height / 2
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

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAKWXicpVZRb9s2EH7Xr+AYYKVWj16zPQQygiLNNnRDuqxN0TwMRctQtMSWIjWSjiMU/u87SpYl0XaArjJskbzjx493x4+WVW2sR6/965XknxM56dJLo701ysXjV6wxK++Sv1kh0JcEwXNTK+nfSbHe9tuHaV4a6+hSKpWhmlmh/WA1VkKfeWl0BtD0nbBecqYGj7fiwf+WSz/GDI/MMyQeajsd3VFo17uVuS8z5O1KHHOrrVgKa0X+Usii9D1DWrZdNEen05ke6GTooxIeuVWFztEz9BSdwvdn+P6ySLjRzihBlSkIBo8M4VnwTBdJEiaFKfilUMqgW2NVjmnFPC/JvBsj9Id0nkYwHcifN9d/Ueet1IVcNqRKe8gcICF0S2MB6lfmxVtZCaIhDaFD0hnCZZlVVeYcjqHzFjrvoZTzAPYPwqyulQAL5sxa40Prjmn4YPR+kYAbdVAMJIYDwyGuMBzYfpyG0uiQ28uS6ULkbfYh8eoKOFsCLZ4O7puhedmtF5dZXxIftny+sSyCW18RU7+OyiZpX8uV5qF2EZSR9w25ZyodsQohDQH1TS3MsrUudka5RASM5+foSRepJ2m0IcBcWY1g2jBrE83/Lsw3d58E98fmR8loOT5FGBEMLx+aKT60wFdPj4MSkkjieGzzA1HpUzWs7W0TbaGvLq4Es2QUvR4O6ACUgBcJakDD+YzcQqCixMTwoXhHKYwAhpBsYE9wWhEByYjxeiwwGRscaCWcA3VM4+BuEojUfD4uZfpvpSKF/VohTq6kG6svV7IeFW9lcgECHJxeheaIfTg3W/Y78864yyZIgtD5K1eQyhUzbvYC2jmQL1vzzLssCBDVZk3STRRTvrJBZ//QuXiABHKz0h79iJ7txyr8AiFRAFaGfresEqOF191Z7vdO78NPOwhopz/t/O4Y/1xYWAX2+gYOC4iOEnsZVMZmSLacvgdlf47wiRACIxC1E845PnBK3ph1l4EIbEtse520vYk9aN+BiuywHpcp1F9DEOkDJd1uAl57prVldUhu1i5Ob6F74eEWyl+EuDDbXNsL3axLYcWR+n+EeMfokXvIu+lNdIw5Pjk7O8PHDuCoKG44HAf1gll6v/3XkA1j+yUyKobaKMmbkTe9UGvWuGs9gh9krNOeEWJ8WKbyFE0P2kIphUJglTuAQqcOi+OrDCew86WfjNQgwzid4TsFBY4PM+gU6VEOscv/ZAH/owYOm/8AKivb5A==)