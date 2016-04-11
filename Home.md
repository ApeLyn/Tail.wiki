## Tail.Live 开发文档

### [如何在服务器上进行开发](https://github.com/ApeLyn/Tail/wiki/%E5%A6%82%E4%BD%95%E7%99%BB%E5%BD%95%E5%BC%80%E5%8F%91%E6%9C%8D%E5%8A%A1%E5%99%A8)

### [编写你的第一个页面](https://github.com/ApeLyn/Tail/wiki/%E5%BC%80%E5%8F%91%E4%BD%A0%E7%9A%84%E7%AC%AC%E4%B8%80%E4%B8%AA%E7%BD%91%E9%A1%B5)
### 网站配置

Nginx 1.6.3 + Laravel 5 + MongoDB + Redis

### Laravel
> Laravel - The PHP Framework For Web Artisans

[中文文档点击这里](http://laravel-china.org)  
[官方文档点击这里](https://laravel.com/)

### 版本管理——Github

> [Learn Git and GitHub Here](https://guides.github.com/activities/hello-world/)

[Repo地址](https://github.com/ApeLyn/Tail)

开发者协同模式：master为主干。开发者建立branch更改后向master提PR

> [Use Github EZ](https://desktop.github.com/)


### PhpStorm

进入 **设置对话框 → Build, Execution, Deployment → Deployment**，配置开发阶段的代码部署方式。
![image](http://7xq64h.com1.z0.glb.clouddn.com/git.png)


具体配置如上(UserName和password见### [如何在服务器上进行开发](https://github.com/ApeLyn/Tail/wiki/%E5%A6%82%E4%BD%95%E7%99%BB%E5%BD%95%E5%BC%80%E5%8F%91%E6%9C%8D%E5%8A%A1%E5%99%A8))  
再将Deployment里的option选项里upload change选项设置为always。  
自此，你每在PHPSTORM里做更改，代码都会实时同步到服务器上。浏览网页可以看到相应效果~