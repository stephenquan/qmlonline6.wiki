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
                text: qsTr("Sleep Promise Chain")
                onClicked: runAsync()
            }
        }
    }

    Component {
        id: sleepComponent
        Timer {
            property var resolve
            property var reject
            running: true
            repeat: false
            onTriggered: {
                stop();
                resolve();
                Qt.callLater(destroy);
            }
        }
    }

    function sleep(interval) {
        return new Promise(function (resolve, reject) {
            try {
                sleepComponent.createObject(this, { interval, resolve, reject } );
            } catch (err) {
                reject(err);
            }
        } );
    }

    function runAsync() {
        _console.log(1000);
        sleep(1000)
        .then( () => {
            _console.log(2001);
            return sleep(1000);
        })
        .then( () => {
            _console.log(3001);
            return sleep(1000);
        })
        .then( () => {
            _console.log(4001);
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

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAALAHictVZLb9w2EL77VwwUoOCiG2Gd5iQjDWwXPTlxnBj1oQgCmjsrMaZIlaR2Ixj73zuUtOuVRDs1kuqgB2f4zTfDeUiWlbEervxVLcXdkRx8pudGe2uUG69f8MbU3h194DnC/RHQdSGd/0vipv8MF9eiMNalK6lUBhW3qD3spULJKgNva9wvlWaJpBmg3oXXA6xwyWUGX4TRzigcCFa1Fl4aDbyqUC/fuZyVLp8Lo2YjiJZWq8Tue5W5d9kf3GOqzYbNtrOTwYZt3JAyOUvTlHzipYsZ6WmmQ8WTR8gExp1K+tVIzRJIZvPkVnFxl/w3QmitsT+TUoSPxeXjbB7e6OAwp4Bm8Cch4IjJRi59ke3TJV2HW7sIL+HVYqB7S/7n1tSaDv4jCs91rsZ4nWfK2AykXuI3+AWO4S0kLxAxgYxehBDJEyH8aDZdOkeAe7Jd6nYsJzrX+C22NVyeRDtav8JxVKfnnuQWm2SisX2Ouc6NttxuOuKD6poyowp4ihM9ouKN5VWoz6wlk97Q56m/MXZ5Fo6K2+bSnupmU6CdGn+WQx3LK3LJ2JL7a1ki09RiQrky7ygli6wsM+coZ5PZD4c3lsyfBPU/dcZtukbrpeDUn/Zr8dQeJXFllBTNwa70VG144y71yNz2qH2sjPFop8XzWJ5+L0fPau+pQUwj3EX3H3dtWfJJIVbwwZpSOoTzgksdCajR5+TLHVI52lqfukYLNnsyhL1P54bmhw7t/4FG6OYumN0L96Jw0OPgVtZUdAINrCnuFqmTrfEpha/ULwZyYqylziNFYbFCTqFYceWGEqOvrcxzSmQiO42g86ZikQ7a04uJKJkph9QFZbBlS3Q0Xpvv9NRdXuxafRs0JjUhrPlgwln0tdUQSqQ/SrbfxXpS8z424wnhbRPzcHBAqbAUKLy8DQDMF9LN4R52TOYwMgFbGLsGgntRAKNxFRtR3b5W+mhMdpjjsDxk5AHwl8Ohd7xYLA5wuzi2i/u11BeoGRDGm99H/AZQrxaL4xHFPvgHqA/y7fMt/Pa/W3g9tHCI0J4S649pgqLQgxNUbfAG/g5/HmHk4HtqV/P2S0mN7+vylmr489ADuWoxU+rKdak7nVmHlVa1K6bCkzj/7nen29j9oWTJjGZsQq2eHgGmROfo9zTu4S6Ftv8CVb/AuA==)