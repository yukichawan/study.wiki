```python
#Pythonリストをつかったちょっとしたクイズプログラム例
#リストを作成
colors = ["apple", "orange", "banana"]
#input組み込み関数で入力された文字をguess関数に割り当てます
guess = input("今日のデザートは何の果物でしょう？（入力してください）:")
#if関数とin演算子でリストに含まれている単語か判断し結果を出力する
if guess in colors:
    print("正解です！")
else:
    print("外れ！また挑戦してください。")
```