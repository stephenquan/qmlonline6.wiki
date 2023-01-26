You can [run this example online!](https://stephenquan.github.io/qmlonline/?zcode=AAACsnicnVFNSwMxEL3vrxgWD1tYgyIKLtpDWwShSKviRYRmt9M2mE1iMmsty/53sx+WfuClLxCY92aYNzMiN9oSTGlaiOwzEHshG2pFVkt3yI/5RhfkgglfIpQBeBirDVragBSO7r657cPCFoJcAu9NQo1SJSE3RqILY5Ncs9uLKt4TU678a9SrYzVbobWiLb68qfVG/mj+se/7JnDd+anBVbbS1rGFkDIBwy0q2oq5nqNnW5Nb1nO45IQJPBLmoy6CEgh/KIHZWdnUjThxpqoYdmNTzaB11P4LrQltAg+W57hj61mv2wXucDUGBZFWB2SNtveXe7VR+FLfYbCBiRUZhr2jXK2G0p8I53+jMecroojHaQ/u++BtwjmkzOyXVqc7efLTnWREMakzLnGo8/o2UcpU7z9X3V4hqH4BUiG91A==)

```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
Page {
    property list<var> fruits: [
        {n:"apples",p:5.90},
        {n:"bananas",p:3.90},
        {n:"cherries",p:16.90}
    ]
    ListView {
        anchors.fill: parent
        model: fruits
        delegate: ItemDelegate { text: `${modelData.n}, ${modelData.p}` }
    }
    footer: Frame {
        RowLayout {
            Button {
                text: qsTr("Sort By Price")
                onClicked: fruits.sort((a,b) => a.p - b.p)
            }
            Button {
                text: qsTr("Sort By Name")
                onClicked: fruits.sort((a,b) => a.n.localeCompare(b.n))
            }
        }
    } 
}
```