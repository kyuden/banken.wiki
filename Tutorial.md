This tutorial is an introduction to creating authorization with Banken.

It is written for Banken 1.1.0, which requires Ruby >= 3.3 and Rails >= 7.1. See the [README](https://github.com/kyuden/banken#readme) for the full reference and the [CHANGELOG](https://github.com/kyuden/banken/blob/master/CHANGELOG.md) for what changed.

## Requirement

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

We try to implement the process of updating the articles that meet the following requirements for the above `posts_controller.rb`.
 - Can update anyone article in the case of unpublished it.
 - Can't update article in the case of published it.

## Authorization design

Banken does not have constraints and conventions for the authority control.
You can freely design the logic and role for authorization.
This time, it add a `admin` column to the users table. 
`true` means Administrator and 'false' means general user.


```ruby
> User.find(1).admin?
true
> User.find(2).admin?
false
```

If you want to have three or more roles, you can use a Rails `enum`,
If you want to have a plurality of types of roles to one user, You can create the roles table.
Banken can faithfully control authority even if such as requirements. 

## Keep Banken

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

Preparation is very simple, two-step.
 1. `include Banken::Authorization` in `ApplicationController` (the pre-1.1 `include Banken` still works, but it also brings every constant under `Banken` into the controller's constant lookup, so prefer `Banken::Authorization`)
 2. `rails g banken:install` generate `app/loyalties/application_loyalty.rb`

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

Now you keep Banken in your app. Preparation is now ready.

## Loyalty class

It create a loyalty class with the same name as the Controller.
So, You need to create `PostsLoyalty` class with the same name as `PostsController` class.
Namespaces are kept: `Admin::PostsController` uses `Admin::PostsLoyalty` (`app/loyalties/admin/posts_loyalty.rb`).

```shell
> rails g banken:loyalty posts
      create  app/loyalties/posts_loyalty.rb
```

```ruby
#app/loyalties/posts_loyalty.rb
class PostsLoyalty < ApplicationLoyalty
end
```

You can create `PostsLoyalty` that inherits from `ApplicationLoyalty` in `app/loyalties/`

## Control action

```ruby
# app/controllers/posts_controller.rb
class PostsController < ApplicationController
  def update
    authorize! @post

    if @post.update(post_params)
      redirect_to @post, notice: 'Post was successfully updated.'
    else
      render :edit
    end
  end
end
```

It is possible to determine whether processing after by performing `authorize!`.
`authorize!` perform the following processing.

 1. It create a instance of `PostsLoyalty` class with the same name as `PostsController`.
 1. It execute `update?` method in a instance of `PostsLoyalty` class.

In this case, you can imagine that authorize would have done something like this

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
As the first argument `current_user` is executed when you create an instance of `PostsLoyalty` class.
So, You must define the` current_user` in `ApplicationController`.
`@post` of the second argument is an object that you passed as first argument to `authorize! `.
First argument of `authorize!` do not need to pass if it is not necessary.


## Implement Loyalty class

```ruby
# app/loyalties/posts_loyalty.rb
class PostsLoyalty < ApplicationLoyalty
  def update?
    user.admin? || record.unpublished?
  end
end
```

`user`is`current_user`and`record`is`@post`of first argument of `authorize!`.
Banken raise an exception(`Banken::NotAuthorizedError`) in case of returning false by `update?`.
Return `true` or `false` from queries: any truthy value authorizes. A query the loyalty does not define raises `Banken::QueryNotDefinedError`.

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
en:
  banken:
    default: 'You cannot perform this action.'
    posts_loyalty:
      update?: 'You cannot edit this post!'
      create?: 'You cannot create posts!'
```

`Banken::NotAuthorizedError` exposes the loyalty instance as `loyalty` (an instance of `PostsLoyalty`), the query as `query` (`update?`) and the controller path as `controller` (`posts`); the default message is `not allowed to PostsLoyalty#update? on posts`. Do not redirect to `request.referrer`: the `Referer` header is controlled by the client, and `redirect_back_or_to(root_path, allow_other_host: false)` falls back to `root_path` for missing or off-site referrers.

## Making sure every action is authorized

Add `after_action :verify_authorized` to `ApplicationController` and Banken raises `Banken::AuthorizationNotPerformedError` (`PostsController#update did not call authorize! or skip_authorization`) for every action that forgot `authorize!`. Actions that intentionally need no authorization call `skip_authorization`.

```ruby
# app/controllers/application_controller.rb
class ApplicationController < ActionController::Base
  include Banken::Authorization
  after_action :verify_authorized
end
```

## Strong parameters

A loyalty can also decide which attributes may be mass-assigned; `permitted_attributes` reads `params[:post]` and permits what the loyalty lists.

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

## Control view



```erb
<% if loyalty(@post, :posts).update? %>
  <%= link_to "Edit post", edit_post_path(@post) %>
<% end %>
```

You can easily get a hold of an instance of the loyalty through the `loyalty` method in both the controller and the view. Inside `PostsController` views the second argument can be omitted (`loyalty(@post)`); pass it to use another controller's loyalty, e.g. `loyalty(@post, 'admin/posts')`. This is especially useful for conditionally showing links or buttons in the view.
In this case, you can imagine that authorize would have done something like this

```erb
<% if PostsLoyalty.new(current_user, @post).update? %>
  <%= link_to "Edit post", edit_post_path(@post) %>
<% end %>
```

It is now complete.

## And
As you can see, Banken is a small library. But it can separate the logic of Controller and View to Loyalty layer. And it is very useful as Fat Controller measures.
Remember that all of the loyalty class are just plain Ruby classes, which means you can use the same mechanisms you always use to DRY things up. Encapsulate a set of permissions into a module and include them in multiple policies. 
Banken has a very simple internal implementation and barely touches Rails (it only registers its deprecator with `Rails.application.deprecators`), so Rails upgrades are not a problem.
