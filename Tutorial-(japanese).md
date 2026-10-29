本チュートリアルはBankenを利用した権限制御の実装例を紹介していきます。

Banken 1.1.0（Ruby 3.3以上、Rails 7.1以上が必要）を前提にしています。詳細なリファレンスは[README](https://github.com/kyuden/banken#readme)、変更点は[CHANGELOG](https://github.com/kyuden/banken/blob/master/CHANGELOG.md)を参照してください。

## 要件

```ruby
# app/controllers/posts_controller.rb
class PostsController < ApplicationController
  before_action :set_post, only: [:show, :edit, :update, :destroy]

  def index
    @posts = Post.all
  end

  def show
  end

  def new
    @post = Post.new
  end

  def edit
  end

  def create
    @post = Post.new(post_params)
    if @post.save
      redirect_to @post, notice: 'Post was successfully created.'
    else
      render :new
    end
  end

  def update
    if @post.update(post_params)
      redirect_to @post, notice: 'Post was successfully updated.'
    else
      render :edit
    end
  end

  def destroy
    @post.destroy
    redirect_to posts_url, notice: 'Post was successfully destroyed.'
  end

  private
    def set_post
      @post = Post.find(params[:id])
    end

    def post_params
      params.require(:post).permit(:title, :body, :published_at)
    end
end
```

今回は上記の`posts_controller.rb`に対し、以下の要件に満たす記事の更新処理(update)を実装していきます。
 - 未公開記事の場合は誰でも更新(update)できる。
 - 公開記事は管理者しか更新(update)できない。

## 権限の設計

Bankenには、権限制御を行う上での制約や規約が用意されているわけではありません。権限情報の持たせ方や権限判定のロジックは利用者の設計に委ねられます。今回は管理者か一般ユーザかの2種類を区別できればよいのでusersテーブルに`admin`カラムを追加し、管理者の場合は`true`、一般ユーザの場合は`false`を設定することにします。

```ruby
> User.find(1).admin?
true
> User.find(2).admin?
false
```
本チュートリアルでは紹介しませんが、権限が3種類以上存在する場合はRailsのenumを使用したり、1ユーザに複数種類の権限を持たせたい場合はrolesテーブルを作成したりなど要件によって権限の設計は様々だと思います。何れの設計であってもBankenは柔軟かつ忠実に権限制御を行うことが可能です。


## Bankenを飼う

```ruby
# app/controllers/application_controller.rb
class ApplicationController < ActionController::Base
  include Banken::Authorization
end
```

```shell
> rails g banken:install
      create  app/loyalties/application_loyalty.rb
```


準備はとても簡単で2ステップです。
 1. `ApplicationController`に`Banken::Authorization`を`include`する（1.1より前の`include Banken`も引き続き動作しますが、`Banken`配下のすべての定数がコントローラの定数探索に入ってしまうため`Banken::Authorization`を推奨します）
 2. `rails g banken:install`で`app/loyalties/application_loyalty.rb`を作成する

```ruby
#app/loyalties/application_loyalty.rb
class ApplicationLoyalty
  attr_reader :user, :record

  def initialize(user, record)
    @user = user
    @record = record
  end

  def index?
    false
  end

  def show?
    false
  end

  def create?
    false
  end

  def new?
    create?
  end

  def update?
    false
  end

  def edit?
    update?
  end

  def destroy?
    false
  end
end

```

これであなたのアプリでBankenを飼う準備が整いました。

## Loyaltyクラスの作成

Bankenではcontrollerに一対一で紐づく同名のloyaltyクラスを作成していきます。
今回は`PostsController`に対して制御を行うので`PostsLoyalty`クラスを作成する必要があります。名前空間もそのまま対応し、`Admin::PostsController`は`Admin::PostsLoyalty`（`app/loyalties/admin/posts_loyalty.rb`）を使います。

```shell
> rails g banken:loyalty posts
      create  app/loyalties/posts_loyalty.rb
```

`PostsLoyalty`クラスを作成するにはBankenが用意しているgenerateタスクを実行するのが手軽で良いでしょう。

```ruby
#app/loyalties/posts_loyalty.rb
class PostsLoyalty < ApplicationLoyalty
end
```

さきほど作成された`ApplicationLoyalty`クラスを継承する`PostsLoyalty`クラスが`app/loyalties/`配下に作成されました。

## アクションの制御

```ruby
# app/controllers/posts_controller.rb
class PostsController < ApplicationController
  
  # 他の処理は省略
  
  def update
    authorize! @post

    if @post.update(post_params)
      redirect_to @post, notice: 'Post was successfully updated.'
    else
      render :edit
    end
  end
  
  # 他の処理は省略
end
```

更新処理の実行前にBankenが提供する`authorize!`メソッドを呼ぶことで以降の処理が実行可能かどうかを判定することができます。`authorize!`は以下の処理を実行します。

 1. `PostsController`と同名の`PostsLoyalty`クラスのインスタンスを作成する
 1. `PostsLoyalty`クラスのインスタンスの`update?`メソッドを実行する

上記の`authorize!`の処理はちょうど以下と同じような事を行っていると考えると分かりやすいかもしれません。

```ruby
  def update
    raise "not authorized" unless PostsLoyalty.new(current_user, @post).update?

    if @post.update(post_params)
      redirect_to @post, notice: 'Post was successfully updated.'
    else
      render :edit
    end
  end
```

注目する点は`PostsLoyalty`クラスのインスタンスを作成する際に第一引数として`current_user`が実行される事です。なので`ApplicationController`などに`current_user`を定義しておく必要があります。また第二引数の`@post`は`authorize!`の第一引数として渡したオブジェクトです。`authorize!`の第一引数は任意なので必要がなければ渡す必要はありません。


## Loyaltyクラスの実装
では次に`PostsLoyalty`クラスのインスタンスメソッドである`update?`メソッドを実装していきましょう。

```ruby
# app/loyalties/posts_loyalty.rb
class PostsLoyalty < ApplicationLoyalty
  def update?
    user.admin? || record.unpublished?
  end
end
```

`user`は`current_user`で`record`は`authorize!`の第一引数として渡したオブジェクトの`@post`です。これで、未公開記事の場合と現在のユーザが管理者の場合は`update?`が`true`になるように実装できました。`update?`が`false`を返す場合はBankenは例外(`Banken::NotAuthorizedError`)をおこします。queryメソッドは`true`か`false`を返してください（truthyな値はすべて許可になります）。Loyaltyに定義されていないqueryが呼ばれた場合は`Banken::QueryNotDefinedError`になります。

```ruby
# app/controllers/application_controller.rb
class ApplicationController < ActionController::Base
  rescue_from Banken::NotAuthorizedError, with: :user_not_authorized

  private

  def user_not_authorized(exception)
    loyalty_name = exception.loyalty.class.to_s.underscore

    flash[:error] = t "#{loyalty_name}.#{exception.query}", scope: "banken", default: :default
    redirect_back_or_to(root_path, allow_other_host: false)
  end
end
```

```yaml
ja:
  banken:
    default: 'You cannot perform this action.'
    posts_loyalty:
      update?: 'You cannot edit this post!'
      create?: 'You cannot create posts!'
```

`Banken::NotAuthorizedError`は例外が発生したLoyaltyのインスタンスを`loyalty`(PostsLoyaltyのインスタンス)、例外を起こしたメソッド名を`query`(update?)、コントローラのパスを`controller`(posts)で提供するので、必要があればこのように`I18n`を使って任意のエラーメッセージを作成し指定されたページにリダイレクトさせる事が可能です。(デフォルトのエラーメッセージは`message`で取得でき、`not allowed to PostsLoyalty#update? on posts`という形式です)

`request.referrer`へのリダイレクトはしないでください。`Referer`ヘッダはクライアントが自由に設定できるため、オープンリダイレクトか`ActionController::Redirecting::UnsafeRedirectError`になります。`redirect_back_or_to(root_path, allow_other_host: false)`はリファラがない場合も外部サイトの場合も`root_path`にフォールバックします。

## 認可漏れを防ぐ

`ApplicationController`に`after_action :verify_authorized`を追加すると、`authorize!`を呼び忘れたアクションで`Banken::AuthorizationNotPerformedError`（`PostsController#update did not call authorize! or skip_authorization`）が発生します。意図的に認可が不要なアクションでは`skip_authorization`を呼びます。

```ruby
# app/controllers/application_controller.rb
class ApplicationController < ActionController::Base
  include Banken::Authorization
  after_action :verify_authorized
end
```

## Strong parameters

Loyaltyでマスアサインメント可能な属性も決められます。`permitted_attributes`は`params[:post]`からLoyaltyが列挙した属性だけを許可します。

```ruby
# app/loyalties/posts_loyalty.rb
class PostsLoyalty < ApplicationLoyalty
  def permitted_attributes
    user.admin? ? [:title, :body, :published_at] : [:title, :body]
  end
end

# app/controllers/posts_controller.rb
def update
  authorize! @post
  if @post.update(permitted_attributes(@post))
    redirect_to @post, notice: 'Post was successfully updated.'
  else
    render :edit, status: :unprocessable_entity
  end
end
```

## Viewの制御

`update`が実行できる条件を`PostsLoyalty`クラスのインスタンスメソッドの`update?`に実装することができました。Viewでも`update`が実行できる場合にだけ記事の編集リンクを表示させるのが良いでしょう。


```erb
<% if loyalty(@post, :posts).update? %>
  <%= link_to "Edit post", edit_post_path(@post) %>
<% end %>
```

Bankenは`loyalty`というhelperを用意しておりControllerからでもViewからでもloyaltyクラスのインスタンスを作成する事ができます。`PostsController`のView内では第二引数は省略でき（`loyalty(@post)`）、別のコントローラのloyaltyを使いたい場合に`loyalty(@post, 'admin/posts')`のように指定します。これはちょうど以下と同じような事を行っていると考えると分かりやすいかもしれません。

```erb
<% if PostsLoyalty.new(current_user, @post).update? %>
  <%= link_to "Edit post", edit_post_path(@post) %>
<% end %>
```

これでBankenを使った権限制御が実装できました。

## さいごに
Bankenはとても小さなライブラリですがControllerとViewでの権限判定をLoyalty層に分離できFat Controller対策としても有用です。またすべてのLoyaltyクラスは単なるrubyのクラスであることを思い出してください。よって一部の共通処理をモジュールに分離したり、継承を増やすことでDRYにすることも簡単ですし、ライブラリ特有の特殊なDSLを覚える必要もありません。同様にBanken内部の実装も非常にシンプルでRailsにはほとんど手を入れていない（deprecatorを`Rails.application.deprecators`に登録するだけ）ので、RailsのバージョンアップがあってもBankenは今まで通り元気に尻尾を振って動いてくれるでしょう。
