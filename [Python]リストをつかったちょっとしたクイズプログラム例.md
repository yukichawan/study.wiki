'''python
#Pythonリストをつかったちょっとしたクイズプログラム例
#リストを作成
colors = ["apple", "orange", "banana"]
#ユーザー入力を求める関数を作成
guess = input("今日のデザートは何の果物でしょう？（入力してください）:")
#if関数とin演算子でリストに含まれている単語か判断し結果を出力する
if guess in colors:
    print("正解です！")
else:
    print("外れ！また挑戦してください。")
'''