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
    Text {
        id: txt
        x: 50
        y: 300
        width: parent.width - 100
        wrapMode: Text.WrapAtWordBoundaryOrAnywhere
    }
    Component.onCompleted: {
        rect.grabToImage(function (result) {
            img.source = result.url;
            let z = System.image(result.image);
            txt.text = z.width + "x" + z.height;
        } );
    }
}
```

You can [Try it Online!](http://localhost:8000/out/qmlonline6.html?zcode=AAADAHicfVFNT8MwDL33V1g9bUJEg4lL0Q5jpx0QDCbtXFrTRqTxcFOtHep/J/1alzHhQ5T3YufZzzLbExvYmE0hoy9POlCsSBsmlQ/8d6ZIK6nRew0ThB8PbLxhZEKdqAE3IeMA2PInogzgYXZClYMOMjapw6Qok9Q4VESKOACfMfZP5DXpJkIdpcS5iFAb5LUOYB+yvTtJvex85rCD9AU9yBNbPRw7qL3xXGejKYMJMkvOPbi/akJXvsXSXFSb8h8H57M/FnZTihbBLdydZ3C4f6YYg1ZH7Cxcmh1x/ESFjkOuXnipq0OKjGc9rcguXjd/km7uCg3avsYumyWLhMOPLbXjTz4LHRlJGiaMeaHM9GI11hCRU8ERwgK6FFGwenSSrAwc7ft7lRvMhGx/7pNbMHXzrU/CNPYt4NhPfwN+6dvzKLqNjgU19NW1V3u/h1jIZg==)