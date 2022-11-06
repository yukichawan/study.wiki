
404 エラーの送出[¶].  
(https://docs.djangoproject.com/ja/4.1/intro/tutorial03/#raising-a-404-error)
さて、質問詳細ビューに取り組みましょう。このページは、指定された投票の質問文を表示するものです。ビューは次のようになります:　　
```
from django.http import Http404
from django.shortcuts import render

from .models import Question
# ...
def detail(request, question_id):
    try:
        question = Question.objects.get(pk=question_id)
    except Question.DoesNotExist:
        raise Http404("Question does not exist")
    return render(request, 'polls/detail.html', {'question': question})
``` 
新しい概念が出てきました。このビューは、リクエストした ID を持つ質問が存在しないときに [Http404](https://docs.djangoproject.com/ja/4.1/topics/http/views/#django.http.Http404) を送出します。  

polls/detail.html テンプレートに何を書けばよいかは後で解説しますが、さしあたって上の例題を動かしたければ、単に: 
polls/templates/polls/detail.html. 
 
```
{{ question }}
``` 
と書いておいてください。  
ショートカット: [get_object_or_404()](https://docs.djangoproject.com/ja/4.1/topics/http/shortcuts/#django.shortcuts.get_object_or_404)[¶](https://docs.djangoproject.com/ja/4.1/intro/tutorial03/#a-shortcut-get-object-or-404)
[get()](https://docs.djangoproject.com/ja/4.1/ref/models/querysets/#django.db.models.query.QuerySet.get) を実行し、オブジェクトが存在しない場合には [Http404](https://docs.djangoproject.com/ja/4.1/topics/http/views/#django.http.Http404) を送出することは非常によく使われるイディオムです。 Django はこのためのショートカットを提供しています。ショートカットを使って、 detail() ビューを書き換えてみましょう:  
polls/views.py. 
```
from django.shortcuts import get_object_or_404, render

from .models import Question
# ...
def detail(request, question_id):
    question = get_object_or_404(Question, pk=question_id)
    return render(request, 'polls/detail.html', {'question': question})
```
[get_object_or_404()](https://docs.djangoproject.com/ja/4.1/topics/http/shortcuts/#django.shortcuts.get_object_or_404) 関数は、Django モデルを第一引数に、任意の数のキーワード引数を取り、モデルのマネージャの [get()](https://docs.djangoproject.com/ja/4.1/ref/models/querysets/#django.db.models.query.QuerySet.get) 関数に渡します。オブジェクトが存在しない場合は [Http404](https://docs.djangoproject.com/ja/4.1/topics/http/views/#django.http.Http404) を発生させます。  
設計思想

なぜ [ObjectDoesNotExist](https://docs.djangoproject.com/ja/4.1/ref/exceptions/#django.core.exceptions.ObjectDoesNotExist) 例外を高水準で自動的にキャッチせず、ヘルパー関数 [get_object_or_404()](https://docs.djangoproject.com/ja/4.1/topics/http/shortcuts/#django.shortcuts.get_object_or_404) を使うのでしょうか、また、なぜモデル API に [ObjectDoesNotExist](https://docs.djangoproject.com/ja/4.1/ref/exceptions/#django.core.exceptions.ObjectDoesNotExist) ではなく、 [Http404](https://docs.djangoproject.com/ja/4.1/topics/http/views/#django.http.Http404) を送出させるのでしょうか?

答えは、モデルレイヤとビューレイヤをカップリングしてしまうからです。 Django の最も大きな目標の一つは、ルーズカップリングの維持にあります。いくつかの制御カップリングは、 [django.shortcuts](https://docs.djangoproject.com/ja/4.1/topics/http/shortcuts/#module-django.shortcuts) モジュールの中にあります。  
[get_list_or_404()](https://docs.djangoproject.com/ja/4.1/topics/http/shortcuts/#django.shortcuts.get_list_or_404) という関数もあります。この関数は [get_object_or_404()](https://docs.djangoproject.com/ja/4.1/topics/http/shortcuts/#django.shortcuts.get_object_or_404) と同じように動きますが、 [get()](https://docs.djangoproject.com/ja/4.1/ref/models/querysets/#django.db.models.query.QuerySet.get) ではなく、 [filter()](https://docs.djangoproject.com/ja/4.1/ref/models/querysets/#django.db.models.query.QuerySet.filter) を使います。リストが空の場合は [Http404](https://docs.djangoproject.com/ja/4.1/topics/http/views/#django.http.Http404) を送出します。  
テンプレートシステムを使う[¶](https://docs.djangoproject.com/ja/4.1/intro/tutorial03/#use-the-template-system)
投票アプリの detail() ビューに戻りましょう。コンテキスト変数を question とすると、 polls/detail.html テンプレートは次のようになります:  
polls/templates/polls/detail.html.  
```
<h1>{{ question.question_text }}</h1>
<ul>
{% for choice in question.choice_set.all %}
    <li>{{ choice.choice_text }}</li>
{% endfor %}
</ul>
```
テンプレートシステムは、変数の属性にアクセスするためにドット検索の構文を使用します。 {{ question.question_text }} を例にすると、はじめに Django は question オブジェクトに辞書検索を行います。それに失敗したら、今度は属性として検索を行い、このケースの場合は成功します。もし属性の検索に失敗すると、リストインデックスでの検索を行います。  

メソッドの呼び出しは [{% for %}](https://docs.djangoproject.com/ja/4.1/ref/templates/builtins/#std-templatetag-for) ループの中で行われています。 question.choice_set.all は、 Python コードの question.choice_set.all() と解釈されます。その結果、Choice オブジェクトからなるイテレーション可能オブジェクトを返し、 [{% for %}]. 
 (https://docs.djangoproject.com/ja/4.1/ref/templates/builtins/#std-templatetag-for) タグで使えるようになります。  

テンプレートの詳しい動作は [テンプレートガイド](https://docs.djangoproject.com/ja/4.1/topics/templates/) を参照してください。  
### テンプレート内のハードコードされたURLを削除. 
polls/index.html テンプレートで質問へのリンクを書いたとき、リンクの一部は次のようにハードコードされていました:  
```
<li><a href="/polls/{{ question.id }}/">{{ question.question_text }}</a></li>
```
このハードコードされた、密結合のアプローチの問題は、プロジェクトにテンプレートが多数ある場合、URLの変更が困難になってしまうことです。しかし、 polls.urls モジュール の [path()](https://docs.djangoproject.com/ja/4.1/ref/urls/#django.urls.path) 関数で name 引数を定義したので、テンプレートタグの {％url％} を使用して、URL 設定で定義されている特定の URL パスへの依存をなくすことができます:  
```
<li><a href="{% url 'detail' question.id %}">{{ question.question_text }}</a></li>
```
これが機能するのは、 polls.urls モジュールに指定されたURLの定義を検索するからです。 'detail' のURL名は以下の箇所で定義されています:  
```
...
# the 'name' value as called by the {% url %} template tag
path('<int:question_id>/', views.detail, name='detail'),
...
```
投票の詳細ビューの URL を何か他のものに変更したい場合、たとえば polls/specifics/12/ のように変更したいとき、対象となるテンプレートを変更する代わりに、 polls/urls.py を変更します:  
```
...
# added the word 'specifics'
path('specifics/<int:question_id>/', views.detail, name='detail'),
...
```
###URL 名の名前空間[¶]. 
(https://docs.djangoproject.com/ja/4.1/intro/tutorial03/#namespacing-url-names)
このチュートリアルプロジェクトが持つアプリは polls アプリ1つだけです。実際の Django プロジェクトでは、5個、10個、20個、あるいはそれ以上のアプリがあるかもしれません。 Django はどうやってこれらの間の URL 名を区別するのでしょうか？ 例えば、 polls アプリは detail ビューを含みますが、同じプロジェクトにブログのためのアプリがあり、そのアプリも同名のビューを含むかもしれません。 {% url %} テンプレートタグを使ったとき、 Django はどのアプリのビューに対して url を作成すればいいでしょうか？ これを Django にどう知らせればいいでしょうか。  
  
答えは、 URLconf に名前空間を追加すること、です。どうぞ polls/urls.py ファイル内で app_name を追加し、アプリケーションの名前空間を設定してください。  
```
from django.urls import path

from . import views

app_name = 'polls'
urlpatterns = [
    path('', views.index, name='index'),
    path('<int:question_id>/', views.detail, name='detail'),
    path('<int:question_id>/results/', views.results, name='results'),
    path('<int:question_id>/vote/', views.vote, name='vote'),
]
```
それでは polls/index.html テンプレートを変更します。以下の形から.  
```
<li><a href="{% url 'detail' question.id %}">{{ question.question_text }}</a></li>
```
以下の形にし、名前空間つきの詳細ビューを指すようにします:  
```
<li><a href="{% url 'polls:detail' question.id %}">{{ question.question_text }}</a></li>
```



