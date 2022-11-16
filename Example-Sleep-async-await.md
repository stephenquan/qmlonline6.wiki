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
                appendMsg(params.join(" "),"red");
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

    function _asyncToGenerator(fn) {
        return function() {
            var self = this,
            args = arguments
            return new Promise(function(resolve, reject) {
                var gen = fn.apply(self, args)
                function _next(value) {
                    _asyncGeneratorStep(gen, resolve, reject, _next, _throw, "next", value)
                }
                function _throw(err) {
                    _asyncGeneratorStep(gen, resolve, reject, _next, _throw, "throw", err)
                }
                _next(undefined)
            })
        }
    }

    function _asyncGeneratorStep(gen, resolve, reject, _next, _throw, key, arg) {
        try {
            var info = gen[key](arg)
            var value = info.value
        } catch (error) {
            reject(error)
            return
        }
        if (info.done) {
            resolve(value)
        } else {
            Promise.resolve(value).then(_next, _throw)
        }
    }

    function runAsync() {
        _asyncToGenerator( function*() {
            try {
                _console.clear();
                _console.log(1001);
                yield sleep(1000);
                _console.log(2001);
                yield sleep(1000);
                _console.log(3001);
                yield sleep(1000);
                _console.log(4001);
            } catch (err) {
                let scope = [ err.fileName, err.lineNumber ];
                if (err.columnNumber) scope.push(err.columnNumber);
                _console.error(scope.join(":") + ": " + err.message);
            }
        })();
    }
}
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAPDXictVfdb9s2EH/PX0FowEBvmpC0e1IxDEmG7SVtmsZYHooiYKSTxIYiNZKKKwT+33cUZdn6sJ2unR4sSzze/e53XxQvK6UtubE3NU8eT/jgMbpU0molzPj9FWtUbc3Je5YDeT4heF1xY//msOoe3cVkUihtoowLEZOKaZCW9KuJ4FVMrK6hf1WqFFDSqXrr/u7ochdPY3KfKGmUgMFCVsvEciUJqyqQ6VuT09LkYaLEYqSihdUK0edOJLQm/oNZiKRa0cV68WawYT1vSKicRlGEPrHSzBnpYEZDwTd7wDjEXiT6rLikAQkWYfAgWPIYvAwQaK30/w9JQ7of0PYfxg5y5DQmf6IGGIFZ8dQWcZ8x0ZP7aV+SX8ir04HsA1KQa1VLjP0HSCyTuRjr884JpWPCZQpfyI/kjPxOgh8AICAx/kmSJDjA4ge18hk9o7gD67PXo5zILOHL3FZ3WVzawPqZnM3KdNiDXEMTTCTWX2POu9FW3J0HPiiwKTIsgkOY8Da7vNKsciUat2CiO3w8t3dKpxcuVEw31/pcNqsC9NT4VznkUd6gS0qXzC55CVRil3EVS63BlCzisoyNwbQNFt9M71wy3ybYAsUF09ETaMsThi2qfzef2qMkrpTgSbOzKzoXK9aYazkytz5pb5lSFvS0ePbl6bEcvaitxR4xZdiz+49ZahrcCoCKvNeq5AbIZcG4nCFUyUv05RGwHHUtz00jE7o4SGHn06XCESLdBNjCcA3dOLP9Yr/kAj0mt9Kqwgg05Al514DN7AkOCXzGfjFYR8SSy3ymKDRUwJCKjAkzXFFyqXmeYyIj2CmDxqqKzjTRDt7cEiYz5pC4wgzWNAWDE7Y50lM3ebHp9i1plEvU8MQGQ06DrbUkrkS6UNJ+F+1AhR034yFhdTPn4SBAUaKRKLh+cAqoLbgJyTPZIAnJyARZk7FrJGE2KQjFiTU3pfy+dnUvJxudY1rumcvHpfoLJGhmcSBmcoacjTwd23dpY0Bk5DfSejZYZDo3uIC3ukQizCh/9tJ+jPWN4Rwkqs9khPNXNNThCFuj0yLcOiyxgCkSX8OcWnd5TnpGbi0mDpqaRCr0yvBmC61WIQncYxASr/0FXXyLqtWwL8DfBqq9Iyqn/AWYPEE4kiDjEtJRp1ocKbP/DPMRmjZ2u/5Pq8tFnctMYdhR60fc9Im6TROhNgQo5YSj9mGnFrblpCZ8b4tJjejyCTsz7XhGaGsnxXqf6vNdbZQTawLYNkeyXR1Ewz2RLUDSAV3HorCdMzsWpqXeb/hpUtfzjW3zKRElApie69T3u0fms9PTsxmZhoNIu4aMIqfH1Lz6Pmpefx81v07VHGvQAiwxCQ5aTMiPrg7daRPe4UmlrcpIYKG9q8sHHN+fptZdejkpPJTVpfRyC68vqmpTTBcPeOA/evxm/5ESBws8Zgd42sObU1WCMfiRun+WLGg/TNb/Agir2+c=)