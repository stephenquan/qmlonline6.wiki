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
                text: qsTr("Sleep async/await")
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

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAPC3ictVfdb9s2EH/PX0FowEBtmpZ0e1IxDEmG7SVtmiZYHooiYKSTzIYiNZKyKwT+33cUZdn6sJ2unR4sS3e8+92P90HxslLakht7U/P06YQPHuNLJa1WwozfX7FG1dacvGMFkOcTgtcVN/ZvDqvu0V1MpgulTZxzIRJSMQ3Skl6aCl4lxOoa+lelygA1nak37u+OLXfxLCEPqZJGCRgI8lqmlitJWFWBzN6YgpamiFIlwpGJFlarRJ87lcia5A9mIZZqRcN1+HqwYD3vSKiCxnGMMbHSzDnpYMZDxdd7wDjEXiX+pLikAQnCKHgULH0KXgYItFb6/4ekIdsPaPsP9w4K5DQhf6IFGIFZ8cwukj5j4qX7aV+Sn8ir04HuI1JQaFVL3Pv3kFomCzG254MTSieEyww+k+/JGfmdBN8BQEAS/JOmaXCAxfdq5TN6xnAH1mevRznRuYPPc0vdZVG0gfUjOZvV6bAHhYYmmGisv8SdD6OtuHsPfFBgU2RYBIcw4W1WvNKsciWatGDie3w8t/dKZxduq5hurvW5bFYL0FPnXxSQR3mDISldMnvHS6ASu4yrWGoNpuQiKcvEGEzbIPxqeueS+TbFFigumI6XoC1PGbao/t18ao+SuFKCp83OqvhcrFhjruXI3fqkveVKWdDT4tmXp8dy9KK2FnvElGHP7j/mTtPgVgBUhJlGpj+zFeN2hk4lLzGSJ8Bi1LU8d7o0PEhgF9GlwgEiXf/fgnDt3DinvbAXuW0eU1tpVSH/DVki6xqwlS3hkMIn7BYDOSKWXBYzJaGhAoZE5EyYoUTJO82LAtMYwU75M1ZVdKaFdvDmRJjKmEHiCvNX0wwMztfmSEfdZMWm17ekUS7RwpINRpwGW2tJXIG806rkBmi/inagoo6b8YiwupmLcLBBcaqRKLh+dAaoXXATkWeyQRKRkQuyJuPQSMpsuiAU59XcjPLrWuleTjY2x7Q8tLl7p/4CCZpZHIe5nCFno0/H/l3aGBA5+Y20kQ2ETBcGBXirSyTCjPJnL+3HWN84LkCi+VzGOH1FQx2OqHU6LcJtwBLLlyLxNcyZdZfnpGfk1mLioKvJTkXeGN7sQqtVRAL3GETEW39BD9+iai3s2+CvA9XeEZUz/gJMniAcSJBzCdmoU4VHyuw/w3yCpt273fin1eV2nctc4baj1Q+46CN1iyZK7RagllOO24edWtiWk5rwvS0mNaLLJ+zMrOM5oa2fDOt9as93tVFOrAlg2xzpdnUQD9fEdgGSDug6tgvbObPjYVrq/YIfJnU939g2HxJxKoDpuU79sHtgPjs9PZvRaTiIrGvIqHJ6zMyrb2Pml29j5tepmWMNWoAlJsVBiwn5wdWhO2vCWzyntFUZCyy0t3X5iOP749S7Sy+nhUeyupReL/T24qo2i6nwQAT+k8cv9p8oSRDiITvAsx7enKkSjMFP1P2zJKT9MFn/C4xn22g=)