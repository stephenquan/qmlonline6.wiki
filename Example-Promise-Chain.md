```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
Page {
    ListView {
        anchors.fill: parent 
        clip: true
        model: ListModel {
            id: _console
            function appendMsg(msg,col) {
                append({msg,col,ts:Date.now()});
            }
            function log(...params) {
                console.log(...params);
                appendMsg(params.join(" "),"black");
            }
            function error(...params) {
                console.log(...params);
                append(params.join(" "),"red");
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
                    text: index + 1
                    color: "grey"
                }
                Text {
                    Layout.fillWidth: true
                    text: msg
                    color: col
                    wrapMode: Text.WrapAtWordBoundaryOrAnywhere
                }
                Text {
                    text: Qt.formatTime(new Date(ts),"h:mm:ss ap")
                    color: "grey"
                }
            }
        }
        ScrollBar.vertical: ScrollBar {
            width: 20
            policy: ScrollBar.AlwaysOn
        }
    }

    footer: Frame {
        RowLayout {
            width: parent.width
            Button {
                text: qsTr("Simple Promise Chain")
                onClicked: runAsync()
            }
        }
    }

    function runAsync() {
        Promise.resolve(1001)
        .then( (result) => {
            _console.log(result);
            return 2001;
        })
        .then( (result) => {
            _console.log(result);
            return 3001;
        })
        .then( (result) => {
            _console.log(result);
        })
        .catch( (err) => {
            let scope = [ err.fileName, err.lineNumber ];
            if (err.columnNumber) scope.push(err.columnNumber);
            _console.error(scope.join(":") + ": " + err.message);
        })
        ;
    }
}
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAInnictVZLb9swDL7nVwgeMNhYJiTbzUE3pB126rvFehiGQpUZW6sseZJc1yjy30c/msSPdiu26hBLIvXxI0VSEWmmjSNn7iwX/HYiOkt6oJUzWtr+/iErde7s5JTFQB4mBMehsO6bgKJdVoMpnmhj6UpIGZKMGVCObKRciiwkzuSw2Up1BKhZQR1V0x2saogoJNdcK6sldASrXHEntCIsy0BFRzb2UxtPuZZBD6KmVSv5D63K1NnwC3NAlS78YB0sOgfW44akjn1KKfrEUjtmpKVJu4qLJ8hUjBsV+lML5XvEC6bejWT81vs7QmCMNv+T0ggfA9HTbLYzvDiIMaAh+YoI0GNSiMgl4SZd6F31U2+S9+TDrKN7g/7HRucKL/4cuGMqln28xjOpTUiEiuCevCVz8pl4bwDAIyFOOOfeMyE810WTziPALdkmdRuWA51LuB87Wg2Hokda78h8VKfl7sUGSm+gsX6JucaNutyuGuKd6hoywwp4jhN+RsWFYVlVn2FNhl7hcumutIn2q6tipjwxS1UWCZih8Rc51LA8Q5e0SZm7FCn4CltMVa6+s5iSSZimobWYs17wz+EdS+YLjv1P7jND78A4wRn2p83eeGr3kjjTUvBy5xRdyoKV9kT1zK0n9WeltQMzLJ6n8vRPObqfO4cNYhjhJrq/7KXxvQts8Fhap0anwgI5SJhQIxHV6gCduQWsR5OrpS0V94NnY/jo1GOf2h7bYdSapQawQd2BP5/N5ltY6hJQPvFRmksXkL1PPWeudztbq9VtUwZcbhTezGy+Faxfw8THVzKxi8SZ4wlCYc8fwZHgiOU6A7JHvlfvQtUQ4BiTaVqvpFBwnKc3YMiPrgtiVWNSrJk8VY1O0GDRLLfJULgY96B5jJqDzfsRegF2QA8LET8VTArW4p+HcQ8XbeqsfwOzlSoz)