PunditではModel毎にPolicyクラスを作り、PolicyクラスにはControllerのActionに紐づくメソッド(action + ?)を実装するため、Punditを使う上ではModel, Policy, Controllerに1対1対1という制約が暗黙的に生まれます。
基本的にはArticle Modelを扱うのはArticlesControllerなのでArticlePolicyがあれば良く、Model, Policy, Controllerが1対1対1でも問題はありません。 しかし、アプリが複雑になっていき特定のModelを扱うControllerが複数存在する場合、つまり1つのModelに対し複数のPolicyが必要になる場合があります。(例えばAdmin::UsersControllerとUsersController双方同じUser Modelを扱う場合など) PunditはPolicyをレコードから解決するため、既定ではどちらのControllerでもUserPolicyが使われます。別のPolicyを使うことはできますが、呼び出し側で毎回`authorize @user, policy_class: Admin::UserPolicy`(Pundit 2.0以降)や`authorize [:admin, @user]`のように指定する必要があります([Pundit issue #241](https://github.com/varvet/pundit/issues/241)、[PunditのREADME](https://github.com/varvet/pundit#policy-namespacing)参照)。

BankenはPunditライクなAPIを保ちつつPunditとは異なりModelには依存せず、ControllerごとにLoyaltyクラス(PunditのPolicyと同じ役割のクラス)を作成し、コントローラのパスから自動で解決します。Admin::UsersControllerではAdmin::UsersLoyalty、UsersControllerではUsersLoyaltyが呼び出し側で何も指定せずに使われるので、アプリが複雑になりModel、Controllerの関係が複雑になっても、一貫してBanken本来の使い方を続けることが可能です。

(BankenのLoyaltyクラスはModelに依存しないので、Punditでいうところの[Scopes機能](https://github.com/varvet/pundit#scopes)は存在しませんが、同様に動作するメソッドをModelに実装してもさほど問題ないと考えています。)
