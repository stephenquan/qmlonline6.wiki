```qml
import QtQuick
import QtQuick.Controls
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
    Component.onCompleted: {
        rect.grabToImage(function (result) {
            img.source = result.url;
        } );
    }
}
```

You can [Try it Online!](http://localhost:8000/out/qmlonline6.html?zcode=AAAB+nicbVAxbgIxEOz9ihUVNBZKlOZQKio6iPiA49v4rPi8aG8tEkX8Pb7AnWPEFNbOaL0zGt+fiAUOckjefipfUb2lKExhUHvjEH4UZLyhFRNdmPgI3zbAWZ+FrwZe1jP7rtjZt9JVSofedVJJlgJxAwvGdjGLj6xHmGg74kFbjIK8iw2cDOe5WrrZPq8rdbK+kyd74uyHJcFFlXfXl1KmEnzv/nfw9LCE6/ct5a5jTqkpjnNAwXyh3BsL1Y7N+5H+rJYfKVrxFGHJOKQgq7sasrkeKLFFeIXrik4cNiU9rDa3BBf1C9r8f7Q=)