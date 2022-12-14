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
             text: "1 + 2 + 3 + 4"
             onTextChanged: Qt.callLater(calc)
         }
         ConsoleView {
             id: _console
             SplitView.fillWidth: true
             SplitView.fillHeight: true
         }
    }

    function calc() {
        let console = _console;
        try {
            console.clear();
            let val = eval(expr.text);
            console.log(val);
        } catch (err) {
            console.error(err.message);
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
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAQH3icpVdtc9M4EP6eX6EzTMc5cgr0+NBxJ8cUjtdpKdAO3DdQ7U2sIltGkutmOvnvt5Idv8VOOc4zjS3to9Wzq9XulieZVIZ8NB9zHn6f8M6QvpCpUVLo/vwpW8vc6MkHtgJyNyH4XGSCm88cimrsHpaGsVSaLrkQAcmYgtQ0Uqk4jpnhMg1QNf0MyvCQiQZxCbfmZcRNW6d9eBQQuM1Ud7am4Pb7wiMTB8SoHMZgmYIlKAXRG+Cr2GwZ0tgNyZwcdlcapBMQ7wl5RA7x70/8e+p1ITK1nF/ELF1B5KxCg8QpM6B8/AqnDXzTfKKftRTQd9/W1K9hKf+f5lrY1tIurqSymbjXMk9DeybE8vWnLUICDKmokEXN6riWG7Xu0a8gNBTAlD897gituhsmUBXgy7cHSq2Le7CtDiFXPuJa0g1SNGFMfDzE6cjOKJLKAmgCWmO8ttdPml/38wqsukaRdf7SzrX9c6LXaXhSsE5YWiSrBfV07UuN9oex32f51a25lK8hBcUMMq2X/L4DHnZx25vaMLylC/LkeBBSxBxPzi9RfyFsaIeOPscaFa45iKh0BXW//rfYmEwH83lRFBRRK65pKJO5jpni6WquQJt5uf7Zj0UC4krmKoWD5SK71jI9cCQWD+/ce/NtOsy4S+QdLkQy5YBaNf2Q6q9LMZwuKqc0Omg9Pb56KRXxrQo0JBeGyGVbQTmp9/lvS4EbSH7dgxjGBlPS3GrR84d35caUR5tnlSf3ua7NoXKe/bzXdfb52r53WwXUcIMh9Ih4M+Lhq56XBQbwHo2bUck2Zu85k10F+27/jhFNGhA8hfd5cgXKmhE4M4bTw/DWm6k/kEIwN8zn7TxOfySiVzb/a3WdnHLdLqmh4FkrcycyAqyqFnRmP3vZqLK8Fu/mJJZlkEZneuUnejULpeh7sQT4d5V4ZnTwN1YymsrCn276aTpXtni+TSO4xeMMZZ4a8kc7FbXTLRKCFeoKyCvFEmhtXJSFbGs7vbE/bhK1HT6ucVcs/L5SuAva+glCgxVXwE4REFIFhDtOB+QJeUa8BwDgETz3B2EYej1y9vkki/IEesoqYlWP4EYduS38A2FY6tpfo8m2t0BP70gqI/C1IyoUy+zhBm5z+gWHJ+aLVNFz6xem1ufqJF0XMajuhpufIV4ywg4GU2HCjD35S56An2JA2oGP+Q+zQBwHSRJo7U3HmHsPjo6OvBEC7aC4CPE6iOdM0ZuqFQyaud0QaQVDJgUP1y00PREFW+vztKW+aWzKbqSlsX9Zug1Lb7lNiJRSDASW6AEttAs4Ht+luYElll5Lnvoe8aYz70pggHvDDMpstpdDH/KLLLA57nKoMp3rlIZy3OStrXeOT023rHe5EjMiMzvTYazAYGdAbFh9UDLhGvx6pY/1ToobmCHqGi95P0MNt0O25CVgYhlhIvJev7z0dpO6xdzGyhWegvxzdvoGq/En+JFj1R0qjYilMlXAojVWLAOha/FxecN1rAiN92z24UviW+VO9YVVTX5bLMjTaeWY/Q0O+gc57O9CEJOhz+HSXehyr2ZmtnettTXX5aryez/edhbBT/iky88FwLuL8/c2WvH8TYy9UJvkPb3KeHexGV9YhZYNsRH1dYehdLjPkDI2Heqnm5eRCMOb6JehOyPuwthiMRKO2hbnnuy+pqiiaqW9ha3/quoLv/kXd842Hg==)