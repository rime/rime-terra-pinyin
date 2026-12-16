# 地球拼音

配方：℞ **`terra-pinyin`**

[Rime](https://rime.im) 漢語拼音輸入方案

漢字讀音依照現代標準漢語，拼寫依照 [《漢語拼音方案》](https://zh.wikisource.org/wiki/%E6%B1%89%E8%AF%AD%E6%8B%BC%E9%9F%B3%E6%96%B9%E6%A1%88)

不同於對拼音作大量刪改的僞「全拼」輸入法，本方案與地球人所用「拼音」一致，故名「地球拼音」

## 用法

輸入四聲，用符號 `- / < \` 置於音節末尾。

爲按鍵便利，或以 `;` 代一聲，以 `,` 代三聲，以 `>` 代四聲。

按<kbd>Control+Return</kbd>或<kbd>Shift+Return</kbd>送出已編輯的拼音。

省略聲調或韻母時，於字詞旁顯示其完整拼音標註。
按<kbd>Control+Shift+Return</kbd>送出高亮選中字詞的的完整拼音。

注意：此拼音標註部分由程序自動生成，多音字註音恐有謬誤，只可視作輔助，不應引爲正音。

## 安裝

使用 [東風破 /plum/](https://github.com/rime/plum) 安裝：

```sh
rime install terra-pinyin --frontend auto
```

安裝後按需將方案加入方案列表並重新部署。更多用法，請參閱 [東風破](https://github.com/rime/plum)、[配方文檔](https://github.com/rime/home/wiki/Recipes)。更多配方見 [rime.im/recipes](https://rime.im/recipes/)。

## 授權條款

見 [LICENSE](LICENSE)
