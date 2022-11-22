```qml
import QtQuick
import QtQuick.Controls
import qmlonline
Page {
    Rectangle {
        id: rect
        x: 50
        y: 50
        width: 50
        height: 50
        color: "red"
        Rectangle {
            anchors.centerIn: parent
            width: 30
            height: 30
            color: "orange"
        }
    }
    Image {
        id: img
        x: 250
        y: 50
    }
    Frame {
        x: 50
        y: 300
        width: parent.width - 100
        TextEdit {
            id: txt
            width: parent.width
            wrapMode: Text.WrapAtWordBoundaryOrAnywhere
        }
    }
    Component.onCompleted: {
        rect.grabToImage(function (result) {
            let buf = System.image(result.image);
            img.source = txt.text = buf.toDataURL();
        } );
    }
}
```

You can [Try it Online!](http://localhost:8000/out/qmlonline6.html?zcode=AAADJ3icbVJNb4JAEL3zKzae9NCNremFpgdr28SkTau18bzCCJvCjh2GKGn4711EhFXmQOY95s3Hy+p0h8RiwYtcBz+edqCcoWHCJGv43zRBk2gD3qeKQPx5wsYSAlYmShpchQ59QZY/Ewdf3I/PqHDQXoccO0wMOorZoQJMkHwxIAgHZ7JvdBXKBDFSJgMwDDQ3vtgpsrlTdBo7GTtsM/qCbsYj2XnQblB67XeetqY0Jug06npw12tCLX8llXblV5ZNxlee1WfJIxI34rZTsYIDv4SaL6ypluJDrxPdZu5/Urt3DME/NpVrC6e8RgqfMDehouKDpqbYx0DQa8wM7fMxVW80VZ4Ag12jXax6KjIitVnh0cThNjcBazRiSJDlCY8urrAdxCbfikfxVWQMqdRHWV1cg9GDe3cayQxzCsCKrAGS7Sk2tV0k47Ni9b18G3ZEpTiB0iu9f99U0U4=)