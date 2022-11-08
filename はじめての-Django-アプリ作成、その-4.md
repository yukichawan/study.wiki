# 簡単なフォームを書く[¶](https://docs.djangoproject.com/ja/4.1/intro/tutorial04/#write-a-minimal-form)　　

!それでは、前回のチュートリアルで作成した投票詳細テンプレート ("polls/detail.html") を更新して、HTML の <form> 要素を入れましょう。　　
```
<form action="{% url 'polls:vote' question.id %}" method="post">
{% csrf_token %}
<fieldset>
    <legend><h1>{{ question.question_text }}</h1></legend>
    {% if error_message %}<p><strong>{{ error_message }}</strong></p>{% endif %}
    {% for choice in question.choice_set.all %}
        <input type="radio" name="choice" id="choice{{ forloop.counter }}" value="{{ choice.id }}">
        <label for="choice{{ forloop.counter }}">{{ choice.choice_text }}</label><br>
    {% endfor %}
</fieldset>
<input type="submit" value="Vote">
</form>
```
簡単に説明:  
  
上のテンプレートは、各質問の選択肢のラジオボタンが表示するものです。各ラジオボタンの value は、関連する質問の選択肢のIDです。各ラジオボタンの name は "choice" です。つまり、投票者がラジオボタンの1つを選択し、フォームを送信すると、POSTデータ choice=# （＃は選んだ選択肢のID）が送信されます。これは、HTMLフォームの基本的な概念です。  
フォームのアクションを{% url 'polls:vote' question.id %}に設定し、method="post "を設定します。このフォームを送信すると、サーバーサイドのデータが変更されるため、method="post" (method="get" とは異なる) を使用することは非常に重要なことです。サーバーサイドのデータを変更するようなフォームを作成する場合は、必ず method="post" を使用してください。このコツは Django に限ったことではなく、一般的な Web 開発の良い習慣です。  
forloop.counter は、 [for](https://docs.djangoproject.com/ja/4.1/ref/templates/builtins/#std-templatetag-for) タグのループが何度実行されたかを表す値です。  
(データを改ざんされる恐れのある) POST フォームを作成しているので、クロスサイトリクエストフォージェリを気にする必要があります。ありがたいことに、 Django がこれに対応するとても使いやすい仕組みを提供してくれているので、あまり心配する必要はありません。手短に言うと、自サイト内を URL に指定した POST フォームには全て、 [{% csrf_token %}](https://docs.djangoproject.com/ja/4.1/ref/templates/builtins/#std-templatetag-csrf_token) テンプレートタグを使うべきです。  
送信されたデータを処理するための Django のビューを作成しましょう。 [チュートリアルその 3]. 
 (https://docs.djangoproject.com/ja/4.1/intro/tutorial03/) で、以下のような投票アプリケーションの URLconf を作成したことを思い出しましょう:  
```
path('<int:question_id>/vote/', views.vote, name='vote'),
```
このとき、 vote() 関数のダミー実装も作成しました。今度は本物を実装しましょう。以下を polls/views.py に追加してください:  
```
from django.http import HttpResponse, HttpResponseRedirect
from django.shortcuts import get_object_or_404, render
from django.urls import reverse

from .models import Choice, Question
# ...
def vote(request, question_id):
    question = get_object_or_404(Question, pk=question_id)
    try:
        selected_choice = question.choice_set.get(pk=request.POST['choice'])
    except (KeyError, Choice.DoesNotExist):
        # Redisplay the question voting form.
        return render(request, 'polls/detail.html', {
            'question': question,
            'error_message': "You didn't select a choice.",
        })
    else:
        selected_choice.votes += 1
        selected_choice.save()
        # Always return an HttpResponseRedirect after successfully dealing
        # with POST data. This prevents data from being posted twice if a
        # user hits the Back button.
        # POSTデータの処理に成功した後は、常にHttpResponseRedirectを返します。
        # POSTデータの処理に成功した後、常にHttpResponseRedirectを返します。これにより, ユーザーが戻るボタンを押した場合にデータが2回投稿されることを # 防止することができます.
        # ユーザーが戻るボタンを押した場合にデータが二重に投稿されることを防ぎます.
        return HttpResponseRedirect(reverse('polls:results', args=(question.id,)))

```
このコードには、これまでのチュートリアルで扱っていなかったことがいくつか入っています:   

[request.POST](https://docs.djangoproject.com/ja/4.1/ref/request-response/#django.http.HttpRequest.POST) は辞書のようなオブジェクトです。キーを指定すると、送信したデータにアクセスできます。この場合、 request.POST['choice'] は、選択された選択肢の ID を文字列として返します。 [request.POST](https://docs.djangoproject.com/ja/4.1/ref/request-response/#django.http.HttpRequest.POST) の値は常に文字列です。  
  
Django では、同じ方法で GET データにアクセスするために [request.GET](https://docs.djangoproject.com/ja/4.1/ref/request-response/#django.http.HttpRequest.GET) も提供しています。ただし、このコードでは、POST 呼び出し以外でデータが更新されないようにするために、[request.POST](https://docs.djangoproject.com/ja/4.1/ref/request-response/#django.http.HttpRequest.POST) を明示的に使っています。  
  
POST データに choice がなければ、 request.POST['choice'] は [KeyError](https://docs.python.org/3/library/exceptions.html#KeyError) を送出します。上のコードでは [KeyError](https://docs.python.org/3/library/exceptions.html#KeyError) をチェックし、 choice がない場合にはエラーメッセージ付きの質問フォームを再表示します。  
  
choice のカウントをインクリメントした後、このコードは、 通常の [HttpResponse](https://docs.djangoproject.com/ja/4.1/ref/request-response/#django.http.HttpResponse) ではなく [HttpResponseRedirect](https://docs.djangoproject.com/ja/4.1/ref/request-response/#django.http.HttpResponseRedirect) を返します。 [HttpResponseRedirect](https://docs.djangoproject.com/ja/4.1/ref/request-response/#django.http.HttpResponseRedirect) はひとつの引数（リダイレクト先のURL）をとります (この場合にURLをどう構築するかについては、以下のポイントを参照してください)。  

As the Python comment above points out, you should always return an [HttpResponseRedirect](https://docs.djangoproject.com/ja/4.1/ref/request-response/#django.http.HttpResponseRedirect) after successfully dealing with POST data. This tip isn't specific to Django; it's good web development practice in general.  
上の Python のコメントで指摘されているように、POST データをうまく扱った後は、常に HttpResponseRedirect を返すべきでしょう。このコツは Django に限った話ではありませんし、一般的な Web 開発の良い習慣です。  
この例では、 [HttpResponseRedirect](https://docs.djangoproject.com/ja/4.1/ref/request-response/#django.http.HttpResponseRedirect) コンストラクタの中で [reverse()](https://docs.djangoproject.com/ja/4.1/ref/urlresolvers/#django.urls.reverse) 関数を使用しています。この関数を使うと、ビュー関数中での URL のハードコードを防げます。関数には、制御を渡したいビューの名前と、そのビューに与える URL パターンの位置引数を与えます。この例では、 [チュートリアルその 3](https://docs.djangoproject.com/ja/4.1/intro/tutorial03/) で設定した URLconf を使っているので、 [reverse()](https://docs.djangoproject.com/ja/4.1/ref/urlresolvers/#django.urls.reverse) を呼ぶと、次のような文字列が返ってきます. 
'/polls/3/results/'. 
この 3 は question.id の値です。 リダイレクト先の URL は 'results' ビューを呼び出し、最終的なページを表示します。

[チュートリアルその 3](https://docs.djangoproject.com/ja/4.1/intro/tutorial03/) で触れたように、 request は [HttpRequest](https://docs.djangoproject.com/ja/4.1/ref/request-response/#django.http.HttpRequest) オブジェクトです。 [HttpRequest](https://docs.djangoproject.com/ja/4.1/ref/request-response/#django.http.HttpRequest) オブジェクトの詳細は [リクエスト・レスポンスオブジェクトのドキュメント](https://docs.djangoproject.com/ja/4.1/ref/request-response/) を参照してください。

誰かが質問の投票すると、 vote() ビューは質問の結果ページにリダイレクトします。このビューを書きましょう:  
```
from django.shortcuts import get_object_or_404, render


def results(request, question_id):
    question = get_object_or_404(Question, pk=question_id)
    return render(request, 'polls/results.html', {'question': question})
```
[チュートリアルその 3](https://docs.djangoproject.com/ja/4.1/intro/tutorial03/) の detail() とほぼ同じです。テンプレートの名前のみ違います。この冗長さは後で修正することにします。  

それでは polls/results.html テンプレートを作成します.  
```
<h1>{{ question.question_text }}</h1>

<ul>
{% for choice in question.choice_set.all %}
    <li>{{ choice.choice_text }} -- {{ choice.votes }} vote{{ choice.votes|pluralize }}</li>
{% endfor %}
</ul>

<a href="{% url 'polls:detail' question.id %}">Vote again?</a>
```
ブラウザで /polls/1/ を表示して投票してみましょう。票を入れるたびに、結果のページが更新されていることがわかるはずです。選択肢を選ばずにフォームを送信すると、エラーメッセージを表示されるはずです。

→TypeError at /polls/1/vote/　　
Exception Location: | /Users/yuki/mycode/mysite/polls/views.py, line 47, in vote
-- | --
'''
nternal Server Error: /polls/1/vote/
Traceback (most recent call last):
  File "/Users/yuki/.pyenv/versions/3.10.7/lib/python3.10/site-packages/django/core/handlers/exception.py", line 55, in inner
    response = get_response(request)
  File "/Users/yuki/.pyenv/versions/3.10.7/lib/python3.10/site-packages/django/core/handlers/base.py", line 197, in _get_response
    response = wrapped_callback(request, *callback_args, **callback_kwargs)
  File "/Users/yuki/mycode/mysite/polls/views.py", line 47, in vote
    return HttpResponseRedirect(reverse('polls:results', args=(question.id,)))
TypeError: audioop.reverse() takes no keyword arguments
[07/Nov/2022 09:28:21] "POST /polls/1/vote/ HTTP/1.1" 500 59703
'''


ブラウザで /polls/1/ を表示して投票してみましょう。票を入れるたびに、結果のページが更新されていることがわかるはずです。選択肢を選ばずにフォームを送信すると、エラーメッセージを表示されるはずです。  
票を入れるとエラー→
https://stackoverflow.com/questions/42173580/django-tutorial-typeerror-at-polls-3-vote-reverse-takes-no-keyword-argumen
上記参考.  
次のコード行でdjango[リバースメソッドをオーバーライドしています。]. 
  (https://docs.djangoproject.com/en/1.10/ref/urlresolvers/#reverse).  

from audioop import reverse.  
Django のリバースを使用するには、インポートする必要があります。   

from django.urls import reverse.  
また、audioop のリバースが必要な場合は、as構文と同義語を使用できます。   

from audioop import reverse as audio_reverse.  
[シェア](https://stackoverflow.com/a/42173637).  
  
注釈

これまで作ってきた vote() ビューのコードは、小さな問題を抱えています。最初にデータベースから selected_choice オブジェクトを取得し、そこで votes の新しい値を計算し、データベースにそれを戻して保存します。もしウェブサイトのユーザー 2 人が まったく同時に 投票しようとすると、誤りが発生します。votes の元の値が 42 だったとしましょう。その時、両方のユーザーに対して新しい値として 43 が計算され保存されます、しかし 44 が本来想定される値です。

この問題は、「競合状態」と呼ばれています。この問題に興味がある人は、[Avoiding race conditions using F()](https://docs.djangoproject.com/ja/4.1/ref/models/expressions/#avoiding-race-conditions-using-f) を読むと、この問題の解決方法がわかりま. 

#汎用ビューを使う:
 コードが少ないのはいいことだ[¶](https://docs.djangoproject.com/ja/4.1/intro/tutorial04/#use-generic-views-less-code-is-better).  
detail() ( [チュートリアルその 3](https://docs.djangoproject.com/ja/4.1/intro/tutorial03/) ) と results() ビューはとても簡単で、先程も述べたように冗長です。投票の一覧を表示する index() ビューも同様です。  
これらのビューは、URL で渡されたパラメータに従ってデータベースからデータを取得し、テンプレートを読み込んで、レンダリングしたテンプレートを返すという、基本的な Web 開発の一般的なケースを表しています。これは非常に一般的なので、 Django は "generic views" システムと呼ばれるショートカットを提供します。  
汎用ビューとは、よくあるパターンを抽象化して、 Python コードすら書かずにアプリケーションを書き上げられる状態にしたものです。

これまで作成してきた poll アプリを汎用ビューシステムに変換して、 コードをばっさり捨てられるようにしましょう。変換にはほんの数ステップしかか かりません。そのステップは:  

URLconf を変換する。  
古い不要なビューを削除する。  
新しいビューに Djangoの汎用ビューを設定する。  
詳しく見てゆきましょう。  

]なぜコードを入れ換えるの？  

一般に Django アプリケーションを書く場合は、まず自分の問題を解決するために汎用ビューが適しているか考えた上で、最初から汎用ビューを使い、途中まで書き上げたコードをリファクタすることはありません。ただ、このチュートリアルでは中核となるコンセプトに焦点を合わせるために、わざと「大変な」ビューの作成に集中してもらったのです。  

電卓を使う前に、算数の基本を知っておかねばならないのと同じです。  
  
URLconf の修正[¶](https://docs.djangoproject.com/ja/4.1/intro/tutorial04/#amend-urlconf)
まず、 URLconf の polls/urls.py を開き、次のように変更します:

```
from django.http import HttpResponseRedirect
from django.shortcuts import get_object_or_404, render
from django.urls import reverse
from django.views import generic

from .models import Choice, Question


class IndexView(generic.ListView):
    template_name = 'polls/index.html'
    context_object_name = 'latest_question_list'

    def get_queryset(self):
        """Return the last five published questions."""
        return Question.objects.order_by('-pub_date')[:5]


class DetailView(generic.DetailView):
    model = Question
    template_name = 'polls/detail.html'


class ResultsView(generic.DetailView):
    model = Question
    template_name = 'polls/results.html'


def vote(request, question_id):
    ... # same as above, no changes needed.
```

ここでは、[ListView](https://docs.djangoproject.com/ja/4.1/ref/class-based-views/generic-display/#django.views.generic.list.ListView) と [DetailView](https://docs.djangoproject.com/ja/4.1/ref/class-based-views/generic-display/#django.views.generic.detail.DetailView) を使用しています。これらのビューはそれぞれ、「オブジェクトのリストを表示する」および「あるタイプのオブジェクトの詳細ページを表示する」という二つの概念を抽象化しています。  

各汎用ビューは自分がどのモデルに対して動作するのか知っておく必要があります。これは、 model 属性を使用して提供されます。  
[DetailView](https://docs.djangoproject.com/ja/4.1/ref/class-based-views/generic-display/#django.views.generic.detail.DetailView) 汎用ビューには、 "pk" という名前で URL からプライマリキーをキャプチャして渡すことになっているので、 汎用ビュー向けに question_id を pk に変更しています。  
デフォルトでは、 [DetailView](https://docs.djangoproject.com/ja/4.1/ref/class-based-views/generic-display/#django.views.generic.detail.DetailView) 汎用ビューは <app name>/<model name>_detail.html という名前のテンプレートを使います。この場合、テンプレートの名前は "polls/question_detail.html" です。 template_name 属性を指定すると、自動生成されたデフォルトのテンプレート名ではなく、指定したテンプレート名を使うように Django に伝えることができます。また、 results リストビューにも template_name を指定します。これによって、 結果ビューと詳細ビューをレンダリングしたとき、（裏側ではどちらも [DetailView](https://docs.djangoproject.com/ja/4.1/ref/class-based-views/generic-display/#django.views.generic.detail.DetailView) ですが）それぞれ違った見た目になります。  

同様に、 [ListView](https://docs.djangoproject.com/ja/4.1/ref/class-based-views/generic-display/#django.views.generic.list.ListView) 汎用ビューは <app name>/<model name>_list.html というデフォルトのテンプレートを使うので、 template_name を使って [ListView](https://docs.djangoproject.com/ja/4.1/ref/class-based-views/generic-display/#django.views.generic.list.ListView) に既存の "polls/index.html" テンプレートを使用するように伝えます。  

このチュートリアルの前の部分では、 question や latest_question_list といったコンテキスト変数が含まれるコンテキストをテンプレートに渡していました。DetailView には question という変数が自動的に渡されます。なぜなら、 Django モデル (Question) を使用していて、 Django はコンテキスト変数にふさわしい名前を決めることができるからです。一方で、 ListView では、自動的に生成されるコンテキスト変数は question_list になります。これを上書きするには、 context_object_name 属性を与え、 latest_question_list を代わりに使用すると指定します。この代替アプローチとして、テンプレートのほうを変えて、新しいデフォルトのコンテキスト変数の名前と一致させることもできます。しかし、使用したい変数名を Django に伝えるだけのほうが簡単でしょう。

サーバを実行して、新しく汎用ビューベースにした投票アプリケーションを使ってみましょう。  
→INDEXエラーになる→ur

汎用ビューの詳細は、[汎用ビューのドキュメント](https://docs.djangoproject.com/ja/4.1/topics/class-based-views/) を参照してください。  

フォームや汎用ビューを使いこなせるようになったら、 [チュートリアルその5](https://docs.djangoproject.com/ja/4.1/intro/tutorial05/) に進んで、投票アプリのテストについて学びましょう。