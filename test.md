#MICRO-BLOG
*Athor_by:yusank*<br>
经过前前后后20天的时间终于写完了这个小项目，虽然绝大多数的思想和方法都来源于《**Flask Web开发**-基于Python的web开发实践》这本书，但是我在跟着这本书写这个项目的时候遇到了不少的问题，
对于一个没有开发经验，刚开始学Python的我来说是也算是一个挑战。遇到的问题经过Google和向高手询问，最终写出了这个项目。<br>
下面放几张效果图：<br>
![1](flasky-pic/index_for_stranger.png)<br>
![2](flasky-pic/login.png)<br>
![3](flasky-pic/register.png)<br>
![4](flasky-pic/change_email.png)<br>
![5](flasky-pic/confirm_email.png)<br>
![6](flasky-pic/my_profile.png)<br>
![7](flasky-pic/edit_profile_by_admin.png)<br>
![8](flasky-pic/followe_users.png)<br>
![9](flasky-pic/followes_users.png)<br>
![10](flasky-pic/followed_users_posts.png)<br>
![11](flasky-pic/moderate.png)<br>
实现的功能包括了注册，登录，邮箱验证，用户角色（管理员，普通用户，协管员），自动生产头像，更改资料，更改邮箱，更改密码，发表文章（支持markdown以及预览）。
关注其他用户，对文章的评论，更改已发表的的文章，查看关注用户的文章等。<br>
管理员可以改变任何人的资料和发表的文章以及使不当的评论设为不可见。<br>
协管员可以管理评论。<br>
在前段用了bootstrap框架，因此在手机上看的效果可以如下<br>
![12](flasky-pic/Screenshot from 2016-11-23 17-03-11.png)<br>
除了以上的功能外，本项目还提供了一些API，可以为客户端提供服务。以下为客户端的测试（在terminal模拟客户端）<br>
![13](flasky-pic/get_post_by_api.png)<br>
![14](flasky-pic/get_profile_by_api.png)<br>
![15](flasky-pic/post_a_post_by_api.png)<br>
![16](flasky-pic/get_folloewd_user)post.png)
