Describes a Path and associated properties for stroking and filling. 

# Detailed Description

A Shape contains one or more ShapePath elements. At least one ShapePath is necessary in order to have a Shape output anything visible. A ShapePath itself is a Path with additional properties describing the stroking and filling parameters, such as the stroke width and color, the fill color or gradient, join and cap styles, and so on. As with ordinary Path objects, ShapePath also contains a list of path elements like PathMove, PathLine, PathCubic, PathQuad, and PathArc, together with a starting position.

Any property changes in these data sets will bubble up and change the output of the Shape. This means that it is simple and easy to change, or even animate, the starting and ending position, control points, or any stroke or fill parameters using the usual QML bindings and animation types like NumberAnimation.

In the following example, the line join style changes automatically based on the value of joinStyleIndex:

![image](https://user-images.githubusercontent.com/6844287/202042454-8ae967db-ce61-4ddf-87d9-c5b11eeddfa3.png)

```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Shapes

Page {
    Repeater {
        model: 3
        Frame {
            x: 160 * index + 20
            y: 20
            width: 140
            height: 140

            Shape {
                anchors.fill: parent

                ShapePath {
                    strokeColor: "black"
                    strokeWidth: 16
                    fillColor: "transparent"
                    capStyle: ShapePath.RoundCap

                    property int joinStyleIndex: index

                    property variant styles: [
                        ShapePath.BevelJoin,
                        ShapePath.MiterJoin,
                        ShapePath.RoundJoin
                    ]

                    joinStyle: styles[joinStyleIndex]

                    startX: 30
                    startY: 30
                    PathLine { x: 100; y: 100 }
                    PathLine { x: 30; y: 100 }
                }
            }
        }
    }
}
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAAD43icjVJNTwIxEL33VzQc1ZBVDId6k8REowkfBzXEw7g7spXSNu2AELP/3XYXwYUFeZfdmXlv+mYycmaNIz6gwVymUyZrYbtnNDmj/G5+lINFz1gfJsi/GQ8YokUgdOswYmYyVIJ3Nok7BzP8Q4hYCn7ZTfgZlzrDJT/nV0mtvhK7mS+ZUR5U1/V0jnKSU5WvFUqzO69GgE5z43z7Q6rg0oJDTWyPVar7QHlDhwgfFjTFnlHGCd56V5BOW0eIz2vz3UZOtPLbihxoX7lqbpiCHdFKodh6bA/NXGc9sPtzRFhnLDpahV0T/zRSl/r7uHhR7f8f3QKchKD1UecFHzfSI7aWbnGB6iE8dnEC+UmGEzqVXA4byY3ct+ZZNmOL9RTj+iIOyDyBo5dwzMnh8uvBcrT7KHW4wvLek+Qm3nX48uIEfucYvZ7ZRtVfwQr2AxWR6pM=)