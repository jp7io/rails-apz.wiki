## SimpleForm

##### Add SimpleForm gem and restart server

```bash
echo "gem 'simple_form'" >> Gemfile
bundle install
rails s
```

##### Simplify authors form

```bash
nano app/views/authors/_form.html.erb
```

```erb
<%= simple_form_for(@author) do |f| %>
  <%= f.input :name %>
  <%= f.input :email %>
  <%= f.button :submit %>
<% end %>
```

##### Simplify articles form

```bash
nano app/views/articles/_form.html.erb
```

```erb
<%= simple_form_for(@article) do |f| %>
  <%= f.input :title %>
  <%= f.input :content %>
  <%= f.association :author %>
  <%= f.button :submit %>
<% end %>
```

##### Open forms in the browser to check

```bash
open http://localhost:3000/articles/new
```

```bash
open http://localhost:3000/authors/new
```

##### Add SimpleForm to Git

```bash
git add .
git commit -m "Add SimpleForm"
```

##### Next step: [Bootstrap](https://github.com/jp7internet/rails-apz/wiki/Bootstrap)
