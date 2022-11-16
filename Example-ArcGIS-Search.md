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
                text: qsTr("Search")
                onClicked: searchAsync()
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

    function searchAsync() {
        _asyncToGenerator( function*() {
            try {
                let start = 1;
                while (start >= 1) {
                    let search = yield fetch(`https://www.arcgis.com/sharing/rest/search?q=melbourne&f=pjson&start=${start}`);
                    let searchJson = search.json();
                    let nextStart = searchJson.nextStart;
                    for (let result of searchJson.results) {
                        let item = yield fetch(`https://www.arcgis.com/sharing/rest/content/items/${result.id}?f=pjson`);
                        let itemJson = item.json();
                        _console.log(itemJson.title + ", " + itemJson.owner);
                    }
                    start = nextStart;
                }
            } catch (err) {
                _console.error(err.lineNumber + ": " + err.message);
            }
        })();
    }
}
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAQp3icvVdbb9s2FH7Pr+DUIpBXT16GPQQavCApthZF2rRxsAwYhlSRjiwmEqmQlBUj8H/fISnLujpZB4wPokiey8dzlWiWc6HIF/WloOH9AW0tvbecKcFT2d0/D9a8UPLgc7AE8nRAcJxTqf6gUFZLPQIWJlxIL6Zp6pM8EMAUqU/DlOY+UaKAeivjESClFvVRvzZk6UEjn9yEnEmeQusgLlioKGck5UvX8zxUFWRy0mE3Si231yb8pUcX5DmwyH3K5NIgRyrvjlPmOsSZTEOe+s5tGoT3zqbDvBkGBkJw8b9BExDtAbZ7QxPDMlDgk99RDHRAlTRSiV871lvph9kkP5CffmzR3qItloIXDF10CaEK2DLtyrOXTLnwCWURPJJDckROiPMKABzi40sYhs4ea17y0gbegOAKrA0yi7JHcwWPQ6x6KDzawnpDjgZpKuzOq+PjY6dHsfk36uw1TGJcW+CtPOgjQ2fvw4TT4HEpglxnkm/AeNe4PFXXXERn2lWBWF+IU7YuExB95Ztnw2cRYm1IzwLhrUAoGgaYu/XecDB1wibnKQ3XDS7vNC2DtbxgHXWbAzPFnCsQ/XAdi4znouKsUAqzs+8ka/UHeSVcZwGBCBNn0iPi7C3CvweMeWloTuWahe5kr+G2N9lWhhhUmLiFSKeE53qnVRwEqEIwwrCufhY8oxLcmtMVgAVjBVOkusOc6xYVJdYDN0tBkQxUwiMyJ867366cfonRNI+JQAKt+M+P5++Vyi/hoQCp3IGShLQeZwKCaC0V1pMwwfwHZN9hHap44yC3g8bE1cKN6IUWTb6bz8nPk8owfSjNK6B9EMO4dD2QJkebw5VxuNW125nu5dV3LaTlsu/76e8kZ/4LbNLGZwLgw+Lik24J6H+VUNkCOeCQ5ugXpvpknLEKLR1iI+I3JAwwcjEKZbjvIjY2DdWIoH7lGYkw7HuuDd0pMQmji+ZIOErdI7stcAsZu/EQ5AqqPh3tnaQ66qbxTaBz/4q/AwYiUNjsYzaQyFv6nu9XWDElpDEGrHZwO5ACsdSRjFORYSGTrcM9JeK5CrFVvASmk5V5+G2Rrl2NY2qU9mve7sIMQ89dBSm6YMT91ia1RRYKchdVTUkH1tQKw0klgpdT4uilMyVW+gta7Q6VkTDm4P8GysyISgt/ASZrIGyzEFMGUacr7JbDbeGbYd7D2viuef9+kdVepyzm6HaU+hcy/e1qph6RcQFSaWLPLBq5sEsn3rP3Lpl4x1w2YAe+J3S1N3oiznpBta1InZjYEEhl90uzygOvzeOpBAtIy1zPeaHV1htK+tle83zfS+3xPoxNA3+q5uSoX8PKhOIHtGspfkWSsXg2cgxMFLSmkEbVJ8XXBJu29Gezsiw9PF9i2wh5NpNJIChbztA4amY5Tx7mGaS3HN0Ch/E8143q0Kiev34y8+brSPXeqf+ATAjBLjwtYuhTYcujvbCorr/j9+rtYc6YC+JWrb1IFeFxk9luDv5cNVVTBdm32Ap/0BRW35nml7PXT1adR6PNSWWzMSM1NVdm0q97jaTHTfOfcMvsKaowNN4QLEUOTvU+LzEYX9xk9djG3x6rd/4CnumgNWD7v4tPL8Xi96nIbkFoyL6BrPczkDJYdtt3o9NO3LrVbg7+AcQRPb0=)