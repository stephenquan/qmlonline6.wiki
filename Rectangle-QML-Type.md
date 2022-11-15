# Example Usage

![](https://doc.qt.io/qt-6/images/declarative-rect.png)

The following example shows the effects of some of the common properties on a Rectangle item, which in this case is used to create a square:

```qml
import QtQuick
import QtQuick.Controls

Page {
    Frame {
        Rectangle {
            implicitWidth: 100
            implicitHeight: 100
            color: "red"
            border.color: "black"
            border.width: 5
            radius: 10
        }
    }
}
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAABDnicbY2xDoMwDER3f0XEByA6dGFFqjqWLp1DEgWLgCtjxFDx7yVCoEblBsu+Z91h/yYWVUs9oekAkzOvaBCmMAI8tHfqA2rVjXW/71FPZ0QPPvx6UWtWQIPyQittqS5FcYrvDn0r/9xQIC5Vxs5mCWiIreN8503Qpjv9mLfia8JYW5zGWHfYC2xzgS9BWUY5)
