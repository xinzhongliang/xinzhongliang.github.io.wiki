
## Rails 101 seed档:20个groups各30个posts
Rails 101 练习时使用的seed档。
把下列内容放进seeds.rb文档里就可以里。

```
puts 'Hello World!'
puts "这个种子档会自动建立一个帐号, 并且创建20个 groups, 每个 group 各 30 个 posts"

create_account = User.create([email: 'example@gmail.com', password: '12345678', password_confirmation: '12345678'])

create_groups = for i in 1..20 do
  Group.create!([title: "Group no.#{i}", description: "这是用种子建立的第 #{i} 个讨论版", user_id: "1"])
    for k in 1..30 do
      Post.create!([group_id: "#{i}",content: "这是用种子建立的第 #{k} 个留言", user_id: "1"])
  end
end

```