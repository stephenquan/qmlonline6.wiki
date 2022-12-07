```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
Page {
    ConsoleView {
        id: _console
        anchors.fill: parent 
        clip: true
    }
    
    footer: Frame {
        RowLayout {
            width: parent.width
            Button {
                text: qsTr("Search")
                onClicked: asyncAwait.search()
            }
        }
    }
    
    Fetch {
        id: fetch
    }

    AsyncAwait {
        id: asyncAwait
        function search() {
            _asyncToGenerator( function*() {
                try {
                    let start = 1;
                    while (start >= 1) {
                        let search = yield fetch.fetch(`https://www.arcgis.com/sharing/rest/search?q=melbourne&f=pjson&start=${start}`);
                        let searchJson = search.json();
                        let nextStart = searchJson.nextStart;
                        for (let result of searchJson.results) {
                            let item = yield fetch.fetch(`https://www.arcgis.com/sharing/rest/content/items/${result.id}?f=pjson`);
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
}

// ConsoleView.qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts

ListView {
    anchors.fill: parent 
    clip: true
    model: ListModel {
        id: consoleListModel
        function appendMsg(msg,col) {
            append({msg,col});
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
    function log(...params) {
        console.log(...params);
        consoleListModel.appendMsg(params.join(" "),"black");
    }
    function error(...params) {
        console.log(...params);
        consoleListModel.append(params.join(" "),"red");
    }
    
}

// Fetch.qml
import QtQuick

Item {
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
}
    
// AsyncAwait.qml
import QtQuick

Item {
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
}
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAASQHicrVdtb9s2EP6eX8GpRaGsHr0M+xC48Iq0WLsWbdPGwTpgGFpGOllsKdEhqShG4P++Iynr1bKzYPqgF/Lu+PB499yJZyupDPlkPhU8+n7EO5/0pcyNkkL3x9+xtSyMPvrIlkDujgheKKqlgD85lNWIvXg8I18iP1UPsjxKpdI04ULMyIopyA2pZyPBVzNiVOEVNu7ubomUBtSMvFIsg9YiF7L0gFpj9ip5bNLtAtR9deZfFMbIvKdkLwO3Zkau9aUKgwUwFaXB8UBI5i8F+gJwh0yv8+isZNxQ7cTDrvjmqPvW2tMrMFHac1hixypB9zir7fckm4Xr4aTII8NxW1skvf19cTqX8jXkoJiRKqxVfhwIO2eo9Y5RewkwRBuGcTEnJ892ipQpF0BCL/Ubiu1aoWPPoUaDaw4i9q6g7h5+TY1Z6dl0WpYlRakl1zSS2VSnTPF8OVWgzdTrP7+eZyCuZKFyeJLMV9+0zJ84EPPHd+65+Xq8G3EXyFtURDD+g1oz4QG9HGNnUTmlsUHr4XHtRCoSWhO4kUIYIpO2AT+o9/lvC4EbyB7uQcxWg/kytVb09PGdX5jyePO88uQ+17UxVM6zrwddZ68tUVAhl+HWADXcYAg9JcGEBPiox2WJAbzH4mZ0ZhuzB85kaGBDImbTNQSlxg6i3gTKYHLhnQqew4ciuwJltzFz27DjGWiNBLpjD92lN8dtz20pBLlhOm3TLr3ORI+o/yufH73j2rQofJypeyydyRhQwqq/t689nqp8Uk8P2YqtVpDH7/UyzPRyEknR968XCO+q6U3Pa1GhLLg3eQy3eLSRLBDpT21aalMvQoAlMzCsJVXN2PqB3tibG0Rrv/xcy12x6PtS4Sq4uwuIDMuXAnqQEabEcsUdpifkhDwnwSMACAjGwKMoioIeOHs9tJhdYjCPljIP4Sk5GcxXGINHp6enQTfq7mPeQ3Xx8dkDrENiiAKPbmx9fAymSsVWNlpmbnH6GT/PzGep4hfW7Uytz9VZvi5TUDACvH3kiwgDX7xgit6AMjxiGK712DAAWke9kljn1y1peiZKttbnect8HciWuyileE4s67B1m9wagWf9+TpHaJMSXpZ+kzwPAxIcT4IrgfEXVNo9BJ54/k8MOwAoiLvLV3zk+pldTHT0xlYlB6VG6qtSocSEyJUd6YBVYLB+I0uX5KOSGdcQ1pohViUpbmCCUt8w/fpssbtpsYUpA5PKGCkieP37ZTCkXitzmypXHkry1/t3f2DNvIDrAmvjrgKGslTmCli8xrpiIEqRCgDVG6xjpWK8s7IXT0hojTvTC2ua/DCfk1+PK8fsb0PQP4hhf6+AMiv0OVy67PRrNSOTvbp2r4X2Wv59v7yt/7N7+KSLzwXA28X5BxuqeP4mxY6lDfJARzHeA2zGFavQsiE2Yr7uA5SO9m3Ex6aTuneLMRJhmIahD90JcQljeXYkHLVN2d7codalgmpne4oNm5I64auUx3xvfk0OJH1z9sM/kCTfkfdb+UGo3CBfaxAJxreNh27cMbW0gY+PIsNCqTuTexjlEKFsF16CbWmT3DKjWIcWx8QtOvxBbDZsG83whgk8sbGu0fmk9sjCwCrEpSakB2vijeHDpEqW2BLbT2yNvfUDjWQXlbOwt5V9MCj3RFTW+D0weQdhUYcEW+W49/PcfA7+nnsx9QCo32Htzq/tgyEv25PneSLx6NHq36j0T2iVBkLuGOw/DwpT99FKnyYD5cDnTf7Jnst80O7oFG2BcOvEMh8E1pbEenGxISB0v0+tcoF2dahJkXM67hqexOZfINPHmA==)