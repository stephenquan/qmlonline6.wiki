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
                text: qsTr("Sleep Chain")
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

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAK+HictVZLb9w2EL77VxAKUHDRjbBOc5KRBraLnpw4Toz6UAQBzZ2VGFOkOqR2Ixj73zuUtOuVRDs1kuqgB2f4zTfDeUiVlUXPrvxVreTdkRp8pufWeLTajdcvRGNr744+iBzY/RGj60I5/5eCTf8ZLmFkYdGlK6V1xiqBYDzbS6VWVcY81rBfKu0SSDNAvQuvB1jhUsuMfZHWOKthIFjVRnplDRNVBWb5zuW8dPlcWj0bQbS0WiV+36vMvcv+EB5SYzd8tp2dDDZs44a0zXmapuSTKF3MSE8zHSqePEImMO5U0q9WGZ6wZDZPbrWQd8l/IwSIFn8mpQgfhOXjbB7e6OAgp4Bm7E9CgBGTjVr6ItunS7oOt3aRvWSvFgPdW/I/R1sbOviPIL0wuR7jdZ5pixlTZgnf2C/smL1lyQsASFhGL1LK5IkQfrSbLp0jwD3ZLnU7lhOda/gW2xouT6IdrV/ZcVSn557kCE0y0dg+x1znRltuNx3xQXVNmVEFPMWJHlHxBkUV6jNryaQ39Hnqbywuz8JRCWwu8dQ0mwJwavxZDnUsr8gli6Xw16oEbqjFhHLl3lFKFllZZs5RziazHw5vLJk/Sep/+kxgugb0SgrqT/u1eGqPkriyWsnmYFd6qjeicZdmZG571D5W1nrAafE8lqffy9Gz2ntqENMId9H9x10jTz5pgIqdF0KZSCCtOScf7oDKEGtz6hoj+ezJ0PW+nFuaGya0/QfzoYu7YG4v3IvCAY+DWqGtKPINW1O8EaiDreEpha/UJwZyYmyUySPFgFCBoBCshHZDiTXXqPKcEpjITiPnvK14pHP29GIiSmLKHX1BmYt8CY7GavOdXrrLh12Lb4PGlSGEtRhMNgRfo2GhND6gLZUDvt/Fe1LzPjbjyeCxiXk4OKBUIgUKLm8DAPeFcnN2z3ZM5mxkgm3Z2DUmhZcF4zSmYqOp29dKH43JDnMcloeMPAD+cjjsjheLxQFuF8d2cb+W+gIMZ4Tx5vcRvwHUq8XieESxD/4B6oN8+3wLv/3vFl4PLRwitKfE+2OaoGjwzEmqNvaG/R3+OMKogffUpubtl1YG3tflLdXw56EHatViptSN69J0OrMOK61qV0yFJ3H+3W9Ot7H7M8mSGc3WhFo8PQJMCc7Rb2ncw10Kbf8FgQW9uQ==)