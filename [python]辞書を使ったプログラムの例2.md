```python
#任意のキーを入力させるプログラムを書こう。
#入力されたキーを使って、辞書から、バリューを取得して表示しよう
profile = { "height" : 164.5,
    "eyes" : "brown",
    "area" : "ibaraki",
    "color" : "orange",
    "writer": "Montgomery"
}

#任意のキーを入力させる
n = input("キーを入力してください：")
#入力されたキーを使って、辞書からバリューを取得して表示させる
if n in profile:
    prof = profile[n]
    print(prof)
#対応するキーがない場合見つかりませんと表示。
else:
    print("対応するキーが見つかりません。")
```