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

## gradient : var

The gradient to use to fill the rectangle.

This property allows for the construction of simple vertical or horizontal gradients. Other gradients may be formed by adding rotation to the rectangle.

![](https://doc.qt.io/qt-6/images/declarative-rect_gradient.png)

```qml
import QtQuick
import QtQuick.Controls

Page {
    Frame {
        Column {
            spacing: 20

            Rectangle {
                y: 0; width: 80; height: 80
                color: "lightsteelblue"
            }

            Rectangle {
                y: 100; width: 80; height: 80
                gradient: Gradient {
                    GradientStop { position: 0.0; color: "lightsteelblue" }
                    GradientStop { position: 1.0; color: "blue" }
                }
            }

            Rectangle {
                y: 200; width: 80; height: 80
                rotation: 90
                gradient: Gradient {
                    GradientStop { position: 0.0; color: "lightsteelblue" }
                    GradientStop { position: 1.0; color: "blue" }
                }
            }

        }
    }
}
```

You can [Try it Online!](https://stephenquan.github.io/qmlonline/?zcode=AAADQ3ic3VBBCsIwELznFUsfIK0nrUdBr1ZfENuQLqbZkm4Rkf7dhFqwakHx5pwmO5uZ3cWqJseQcdZifhI4es7WZNmRaYTYSa3gKsBj42Q18IA1mbayD4WAppY5Wp3CPBYjYa9yllYb9fQh4JJCvIIzFlymsPC0VKhLDvylNydDLoXIhI6GlTJH06po1Nd9FZ3EH4drJwtU1ovbO3tjGTDIB6YarlBTg4xk/Z4znzCxg5/7K6/k0WvKofvhMvPPL+OIZT/V8r/P1gud6MQNnkTOiw==)