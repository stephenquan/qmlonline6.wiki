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
            function log(...params) {
                console.log(...params);
                append({msg: params.join(" "),col:"black"});
            }
            function error(...params) {
                console.log(...params);
                append({msg: params.join(" "),col:"red"});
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
                    color: "#888"
                }
                Text {
                    Layout.fillWidth: true
                    text: msg
                    color: col
                    wrapMode: Text.WrapAtWordBoundaryOrAnywhere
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

    function fetch(url, options) {
        return new Promise(function (resolve, reject) {
            try {
                let method = "GET";
                let xhr = new XMLHttpRequest();
                xhr.onreadystatechange = function () {
                    try {
                        if (xhr.readyState !== 4) return;
                        let res = {
                            responseText: xhr.responseText,
                            status: xhr.status,
                            json: function () {
                                return JSON.parse(this.responseText);
                            }
                        };
                        resolve(res);
                    } catch (rsc) {
                        reject(rsc);
                    }
                };
                xhr.open(method, url, true);
                xhr.send();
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

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAPWHicvVdtb9s2EP6eX8GpwCCjmpC0+xAoyIYk2DoMadLGRjOgKAJGOltKKFIlKTtC4f++Iylb1puTbej0wXrhvTy8e+6OzvJCSE0+6o9lFj8eZK3X8EJwLQVT3e+XtBKlVgcf6ALItwOC12Wm9KcMVvWruSiPUyFVOM8Yi0hBJXBNtqsxy4qIaFnC9lMuEkBJY+q9edyxZa4sichdLLgSDFoL85LHOhOcMLHwwzBEVzRXk466deq0w7bgSU+OFgXwxP+Wq4VFjlLhg8i47xFvEsSCRd49o/Gjt+4or4eBgZRC/m/QJCR7gDVPGGJYUA0R+R3NQAfUKkt0Gm0TGy7Nj/1IfiJvDluy9xiLhRQlxxTdQKwpX7CuPbdJJmREMp7AE/mRHJFfifcKADwS4UMcx96eaN6IlSPegOEarCOZQ9mTmcHTkKq5NC5tYL0mR4MyNXbv1fHxsdeTWP8Td24btjBuHfBWHfSRYbL3YcLb4PJK0sJUUmTBhLf4eqZvhUzOTaqorK7lGa9WKci+8/Wz9JnG2BvYOZXhEqTOYoq1u/02TKYObQrBsrja0QrP2IpW6pp33K0P7G0uhAbZp+sYM55jxXmpNVZnP0ku6l/VTPreFJsfkvmDFHmmgFykNOPepKci+AVu5hGwAmTJz1TFY3+yN4abTW2axBx0nPqlZAERhfnS6hMSdCk54dhiayj+VtOXgL1jCQFKPWD5dfuLltXAJhlokoNORUJOiffut5nX7zZG5imVKGAc//X+8g+tixv4WoLS/kB3QtlQcAk0qZTG1hKn2AoA1RusQ81vHOTmyubEN8at6akxTX44PSU/T+rA9KHsbgHjgxjGrZsLZQqMOcxs7p2v5kuwV9fstVROyz3vl39QgkcviEkbnyXAn9PrKzMdMP86zVQL5EBCdq9+j9qujCvW1DIUGzG/JjFF5iILVbxvI46bVmrEUL8JjTAMR6DvqBsQWzCmf47QUZlx2Z2GG8g4mIcg11DN6ugYJfVSt4zvqKn9mXgHHCTVOPfnfKCQN/K93C+xeSpgcySsSXCbSFQuDJPxVubY01RrcU+LeK5DbBwvgJti5SEeM1jlGxyBddpveM2GOVLPX1KGKRhJv4vJNiJTDYWPrgLSgRU4Y3jTqRSrgHjm1QuIs/6CqdugshbGEvzfQNk7ojLGX4DJBQgnLswzDklnKjSvw2PhX8N8hMrmbnf//SZrsp7xucC0o9XPqPTFN0o9IZsClDLCoX3ZqYWmnEQv3k0xiU64HGEHjham21s/ieA9Um06UocTawJMdQ+ddR2EbZ1Qp9hAWuF6LgvNTN/x0LV+dHh41BhyXuxwLhlW3OkvHXB3u2f+WupkqKLfoN1mYf09XLz9Ti52LVmS+HXT7dkxc1rF2NqRY59NaZnzMVzhSc8WWsiwdq7K/B4k+dLegmGLkcBjcJlzJzNxtsKiVGl/8WR4B+5vmlN0/6kib4J/CDw89uPNmMlBKfzXO7zDzUBYH/wNYk3eYg==)