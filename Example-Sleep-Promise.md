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
        _console.clear();
        _console.log(1001);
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

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAALGnictVZdb9M8FL7fr7CC9MrVW6wNuMoEaBviajAGE7tACHnuaWLm2MF2WqKp//09TtI2H95ggjcXbeJz/Pg535ZFaawnl/6ykuL2QA4+2ZnR3hrlxuvnvDaVdwcfeAbk7oDgcy6d/yxh3X2Gh2uRG+vYUiqVkpJb0J7spELJMiXeVrBbKswCUDNAvQuvPazwyEVKvgmjnVEwECwrLbw0mvCyBL145zJauGwujJqNIBpajRK961Tm3qVvuAemzZrONrPjwYZN/CBlMsoYQ5t44WKHdDTZUPH4HjKBcavCvhupaUKS2Ty5UVzcJr9HCKw19m9SivCxsLifzf4NAwcZOjQlbxEBRkzWcuHzdJcubBV+mkXylDw7HOjeoP2ZNZXGwH8E4bnO1BivtUwZmxKpF/CT/EOOyGuSPAGAhKT4IoRIHnDhR7Nu0zkC3JFtU7dlOdG5gp+xreHxKNrS+pccRXU67klmoU4mGpvHHNea0ZTbdUt8UF1TZlgBD3HCv6h4bXkZ6jNtyLBr/Dzx18YuTkOouK0v7Imu1znY6eGPMqhleYkmGVtwfyULoBpbTChX6h2mZJ4WReoc5mwy+2P3xpL5k8D+p065ZSuwXgqO/Wm3Fk/tURKXRklR93axE7XmtbvQo+M2B83f0hgPdlo89+Xpr3L0tPIeG8TUw613f7grS5NPCqAkH6wppANylnOpIw41+gxtuQUsR1vpE1drQWcPurCz6czg/NCh/e9phG7uwrE74U4UAj12bmlNiRGoyQr9bgE72QoeUviO/WIgR8Za6ixSFBZK4OiKJVduKDH6ysosw0RGslMPOm9KGumgHb2YCJMZc0idYwZbugCH47X+RU/d5sW21TdOo1IjwooPJpwFX1lNQol0oaS7XbQjNe98M54Q3tYxCwcBYsKio+DiJgBQn0s3J3dky2RORkeQDRmbRgT3IicUx1VsRLX7Gum9Ptlijt2yz8ge8Pa6wIQCbvsB+dYfh0eHh0c9WethXDzcZzfzOWhKEP3lqxHzAdSzIVQvLD3UvXzz+BOe/+8nvBie0Edo4ke7AE5QFHjiBNYheUm+hDtJGEbwHhvZvPlSUsP7qrjB6v46tEAuG0yG/boqdKsza7FYWbl8KjyO828vQu3G9u6SJjOcvgkOAfwLMAU4hxfXuIXb5Nr8B+Kgx9Y=)