> 例
```xaml
<ComboBox x:Name="ComboBox" SelectionChanged="ComboBox_SelectionChanged"/>
```

`SelectionChanged` でイベント関数を指定し、この場合は `ComboBox_SelectionChanged`

> 選択インデックスの設定と取得
```cs
// 選択の設定 (0 番目に設定)
ComboBox.SelectedIndex = 0;

// 何番目を選択しているかを取得
int n = ComboBox.SelectedIndex;
```
