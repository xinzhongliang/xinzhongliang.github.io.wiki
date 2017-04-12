
2-2 建立新项目
* 建立一个新 Rails 项目: `rails new rails101`;
* 进入新建好的项目, 并建立 git 做版本控制;

2-3 帮 Rails 项目穿上衣服“Bootstrap”
* 帮项目穿上衣服 Bootstrap，挂上 bootstrap-sass 这个 gem
* app/assets/stylesheets/application.scss: 
```
@import "bootstrap-sprockets";
@import "bootstrap";
```
* 新增 app/views/common 文件夹
* 新增 navbar, footer
* 修改全域 HTML 样式 application.html.erb
* 新增一个 welcome controller
* 新增一个空的 Hello World 页面
* 将首页指到 welcome 下的 index.html.erb 页面

2-5 制作漂亮的“提示信息”
* 将 Bootstrap 的 js 提示套件 bootstrap/alert “挂”进项目里面
* 加入 app/helpers/flashes_helper.rb
* 新增 app/views/common/_flashes.html.erb
* 在 application.html.erb 内加入 flash 这个 partial

3-1 建立讨论群的架构
* 设计 Group 的 model 架构
* 产生 groups controller
* 建立 index action 以及 index 的 view
* 在 routing 上挂上 groups

3-2 将首页换成讨论群一览表
* 修改 routing

4-2 实作讨论群“新增”功能
* new, create
* show
* edit, update, destroy

4-6 限制“标题为空”的Group，不能被新增
* 在 Group model 加入“标题限制”
* new, update

4-7 共用“表单”
* 产生 app/views/groups/_form.html.erb (edit, new)
* "move form to partial"

4-8 将表单换为 Bootstrap 提供的版型
* 使用 SimpleForm 简化

5-2 安装 devise gem
