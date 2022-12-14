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
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAH63icpVXbTtwwEH3fr7CCVCXq1hTaBxRUVUBbtRKIchE8VsaZTVwcO7W9LCu0/95xkk2cLIt6sZSLPSczZ64RZaWNIxfuYi74/UQMtvREK2e0tOPzU7bUc2cn31kO5GlCcF1VUrgbAYt2Xy+meKGNpTMhZUoqZkC5XqqNwD1zQqsUVdMbME5wJnvENTy6z5lwoU6/RJYSeKzM8LSjUNu7FZkrUuLMHLbBKgMzMAayryDywq0Z0qLekl2yP/zSIZ2URHvkNdnH6x1e76MhRCvP+aRgKoes9godkqfMgYnxjSc9fNW/YpytljAO39rVH7yR/6e7Hrb2dIhrqKwm9WM2V9znhHi+cRIQkuBIS4V86FgddnJnliP6LYRyCczEyeFA6NU9MImqAB+xTyj1IR7B1jqkzmPEBdIVUnS8IDEmMdliGUXaeAAtwVqs1/D71m10fHc3TAL9VcpRzf9ta0xOhQ37gUtRBWEvdQbYEh505l8D9j7jLftO3Am75LCqApWd2TwubT7lWo4D0ADip1Y8dTb9hGVIlV7EyWoc47nxlf9NZfCI+eB6rhx5Q/Y2Y+XvSAhy1JWSL4aVEBheNFW49p0++Ft9iNr233a4O8bvc4NW0NdL4A7bRcJGBqU2KRE1p1dkj3wk0Q4ARAR7cIdzHo3I+XWpF00GRspaYm2D17uB3HftuPVwNbpebjCyHgwY6Q1J6wQ+NkQLwyqf3LQ2Tm9xe+RutcmOfVyYWZ6bI7VcFGCGBld/QrxhhONnpk3JnM/8tSghVliQfhM7m0xJVBRpWabWRsk25tHOwcFBtIVAWBRXHNtBHjNDH9o5nvZnmyUSFEOlpeDLAE2P5IIt7bkK1PdTqRklgcZxswynzehzP0UopVgIrLTPaKFDwOF2K30HNlj6UwsVRyRKptGdxAKPnmfQTKQXOYwh/8gC/2w9h9VvMGsyGg==)