Qt 6 Widgets 样式表（QSS）备忘清单
===

用 Qt 样式表控制 Widgets 的外观，速查对象名、动态属性、交互状态和滑块子控件。

入门
---

### 加载样式表

将下面三个 CSS 代码块依次保存到同一个 `settings.qss`，再将这段 PySide6 示例保存为同目录下的 `settings.py`。需要 PySide6，运行 `python settings.py`。

```python
from pathlib import Path
import sys

from PySide6.QtCore import Qt
from PySide6.QtWidgets import (
    QApplication, QLabel, QLineEdit, QPushButton, QSlider, QVBoxLayout, QWidget,
)


def build_window():
    window = QWidget()
    window.setWindowTitle("显示设置")
    layout = QVBoxLayout(window)

    name = QLineEdit()
    name.setObjectName("displayName")
    name.setPlaceholderText("显示名称")
    layout.addWidget(name)

    layout.addWidget(QLabel("缩放比例"))
    scale = QSlider(Qt.Orientation.Horizontal)
    scale.setObjectName("scaleSlider")
    scale.setRange(75, 150)
    scale.setValue(110)
    layout.addWidget(scale)

    apply = QPushButton("应用")
    apply.setObjectName("applyButton")
    layout.addWidget(apply)

    def validate():
        name.setProperty("invalid", not name.text().strip())
        style = name.style()
        style.unpolish(name)
        style.polish(name)
        name.update()

    apply.clicked.connect(validate)
    qss = Path(__file__).with_name("settings.qss")
    window.setStyleSheet(qss.read_text(encoding="utf-8"))
    return window


if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = build_window()
    window.show()
    sys.exit(app.exec())
```

`window.setStyleSheet()` 把规则作用到这个窗口及其后代控件。需要应用级样式时，可在 `QApplication` 实例上调用 `setStyleSheet()`。

选择器与状态
---

### 常用选择器

选择器 | 匹配范围
--- | ---
`QPushButton` | 按钮及其子类
`QPushButton#applyButton` | 对象名为 `applyButton` 的按钮
`QLineEdit[invalid="true"]` | `invalid` 属性匹配 `true` 的输入框
`QDialog QLineEdit` | 对话框内任意层级的输入框
`QDialog > QLineEdit` | 对话框的直接子输入框

`#applyButton` 对应 `setObjectName("applyButton")`，区分大小写。它与 Python 变量名和按钮文字无关。

### 应用按钮

```css
QPushButton#applyButton {
  background-color: #2857a5;
  color: #ffffff;
  border: 2px solid transparent;
  border-radius: 6px;
  padding: 6px 14px;
}
QPushButton#applyButton:hover:enabled {
  background-color: #1e4486;
}
QPushButton#applyButton:pressed:enabled {
  background-color: #173466;
}
QPushButton#applyButton:focus {
  border-color: #fbbf24;
}
QPushButton#applyButton:disabled {
  background-color: #e2e8f0;
  color: #475569;
}
```

连续写两个伪状态表示同时满足。悬停和按下可能同时匹配，两条规则优先级相同，因此按下规则放在悬停之后。在同一份样式表里，优先级相同时后写的规则生效。控件自身的样式表优先于从父级或应用继承的样式表。

### 输入框校验

```css
QLineEdit#displayName {
  color: #0f172a;
  background-color: #ffffff;
  border: 2px solid #64748b;
  border-radius: 6px;
  padding: 5px 8px;
}
QLineEdit#displayName:focus {
  border-color: #2563eb;
}
QLineEdit#displayName[invalid="true"] {
  border-color: #b91c1c;
}
```

留空并点击「应用」，边框变红。输入名称后再次点击，恢复普通边框。修改动态属性后可能需要重新计算样式。示例在 `setProperty()` 后对该输入框调用 `unpolish()`、`polish()` 并安排重绘。校验规则放在焦点规则之后，所以出错时即使获得焦点仍显示红色。

子控件
---

### 缩放滑块

```css
QSlider#scaleSlider:horizontal {
  min-width: 140px;
  min-height: 24px;
}
QSlider#scaleSlider::groove:horizontal {
  height: 8px;
  background-color: #e2e8f0;
  border-radius: 4px;
}
QSlider#scaleSlider::sub-page:horizontal {
  background-color: #6ca6ff;
  border-radius: 4px;
}
QSlider#scaleSlider::handle:horizontal {
  width: 16px;
  margin: -4px 0;
  background-color: #173466;
  border-radius: 8px;
}
```

`::groove` 是轨道，`::handle` 是拖动的滑块，`::sub-page` 是滑块朝较小值一侧的轨道。这里滑块沿 8 像素高的轨道移动，上下各用 4 像素负外边距让手柄伸出轨道。规则限定 `:horizontal`，改用纵向控件时需要另外配置尺寸和外边距。

如果样式不生效，先核对控件的对象名、方向以及官方参考中该控件支持的子控件。伪状态用一个冒号，如 `:focus`，子控件用两个，如 `::handle`。

另见
---

### Qt 官方文档

- [样式表语法](https://doc.qt.io/qt-6/stylesheet-syntax.html)
- [控件、属性、伪状态与子控件参考](https://doc.qt.io/qt-6/stylesheet-reference.html)
- [样式表示例](https://doc.qt.io/qt-6/stylesheet-examples.html)
