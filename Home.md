## koa boilerplate

A simple koa2 boilerplate based on webpack3

---

## Table of Contents
1. [Features](#features)
1. [Requirements](#requirements)
1. [Installation](#installation)
1. [Running the Project](#running-the-project)
1. [Project Structure](#project-structure)
1. [Live Development](#live-development)
    * [HTML](#html)
    * [Images](#images)
    * [StyleSheets](#stylesheets)
    * [JavaScript](#javascript)
1. [Routing](#routing)
1. [Webpack](#webpack)
1. [Eslint](#eslint)
1. [Pre-commit](#pre-commit)
1. [Base Configuration](#base-configuration)
1. [In development Mode](#in-development-mode)
1. [In production Mode](#in-production-mode)
1. [Mount](#mount)
1. [TODO](#todo)

---

## Features
This is a starter koa boilerplate app I've put together using the following technologies:

✓ [koa v2](https://github.com/koajs/koa)

✓ [webpack v3](https://github.com/webpack/webpack)

✓ [ES2015+](http://babeljs.io/docs/learn-es2015/)

✓ [Babel](http://babeljs.io/)

✓ [SCSS](http://sass-lang.com/)

✓ [Hot reload](https://github.com/leecade/koa-webpack-middleware)

✓ [Eslint](https://github.com/eslint/eslint)

✓ [pre-commit](https://github.com/observing/pre-commit)

---

## Requirements
* node `^6.0.0`
* npm `^5.0.0`

## Installation
基于 `koa-boilerpate` 开始一个新的项目

```shell
$ git clone http://gitlab.whup.com/UPOem-WebApplication/koa2-boilerplate.git MyApp
$ cd MyApp
$ npm install        # Install project dependencies listed in package.json

```

---

## Running the Project

安装项目依赖成功后，启动开发环境命令如下

```
// run the dev server http://localhost:3000
$ npm run dev:start
```

其他任务脚本

|`npm <script>`     |Description|
|-------------------|-----------|
|`star:dev`         |Serves your app in development mode|
|`star:prod`        |Serves your app in production mode|
|`build`            |Builds the application|
|`lint`             |[Lints](http://stackoverflow.com/questions/8503559/what-is-linting) the project for potential errors|

---

## Project Structure

一般项目结构可以按照`文件类型`、`功能类型`或其他类型设计，每个团队每个项目都可能会有自己的项目结构。而 koa2-boilerplate 奉行『约定优于配置』，按照一套统一的约定进行应用开发。


```
koa2-boilerpate
├── index.js                        # 用于自定义启动时的初始化工作(如配置babel-register)
├── src                             # 应用源代码
|   ├── assets                      # 静态资源
|   |   ├── images
|   |   ├── javascripts
|   |   └── stylesheets
|   ├── config                      # 用于编写配置文件
|   |   └── dictionary.js
|   | 
│   ├── controller                  # 用于解析用户的输入，处理后返回相应的结果
│   |   └── home.js
│   ├── service                     # 用于编写业务逻辑层
│   |   └── user.js
│   ├── middleware                  # 用于编写中间件
│   |   └── response_time.js
│   ├── public                      # 唯一对外开放的文件夹，存放静态文件和编译后的资源文件
│   |   └── favicon.ico
│   ├── view                        # 用于放置模板文件
│   |   └── home.html
│   └── router/                     # 用于配置 URL 路由规则
│   |   └── index.js
├── build                           # 用于编写构建文件
|   ├── chalk.config.js
|   ├── project.config.js
|   └── webpack.prod.js
└── test                            # 用于单元测试
```

---


## Live Development

### HTML

我们使用 webpack 对 `app/assets/*` 目录下的文件进行动态编译打包至 `app/public/*` 目录下，通过 html-webpack-plugin 插件根据模板动态创建 HTML 并且注入 bundle 文件。

```
const generateLayoutHtml = new HtmlWebpackPlugin({
  template: path.join(ROOT_PATH, 'app/view/layout/index_template.html'),
  filename: path.join(ROOT_PATH, 'app/view/layout/index.html'),
});
```


### Images
应用图片默认的位置是 app/assets 文件夹中的 images，通过相关配置会监听并自动将图片自动映射到 app/public 目录下；

你可以这样引用图片:
```
// in HTML
<img src="images/egg_logo.svg" alt="logo">
```

```
// in SCSS
background-image: url("images/egg_logo.svg");
```

### StyleSheets

推荐使用 SASS 进行样式编写；CSS 组织按照页面(page)和框架(framework)进行区分自定义的和第三方库的样式，通过 `@import` 导入到 `application.css`，目录结构形如：

```
├── stylesheets
|   ├── page
|   |    ├── homepage.csss
|   |    └── help.scss
|   ├── framework
|   |    ├── bootstrap.csss
|   |    └── button.scss
|   ├── application.scss
```

### JavaScript

* **应用按照功能模块化进行开发，主要有以下两种约定：**

  * Global Module: 挂载在 window 对象
  * Namespace: 挂载在 app 对象上

* **模块化的几种写法：**

 * 方式一：挂载到 window 对象

    ```
    window.ModuleName = (function() {
      function Fn() {
        this.fn1();
      }

      Fn.prototype.fn1 = function() {}

      return Fn
    })();
    ```

  * 方式二：IIFE

    ```
    window.app = window.app || {};
    (function(app) {
      app.ModuleName = (function() {
        // your code...
      })();
    }).call(window, app);
    ```

    or :

    ```
    (function(global) {
      class ModuleName {
        // your code...
      }

      global.ModuleName = ModuleName
    })(window.appp || (window.app = {}));
    ```

  * 方式三：挂载到 app 对象上

    ```
    class ModuleName {
      // your code...
    }
    window.app = window.app || {};
    app.ModuleName = ModuleName;
    ```

  * 方式四： ES6 Class

    ```
    class ModuleName {
      constructor() {}

      fn() {}
    }
    export default ModuleName
    ```

* **引用方式**

  在应用的 app/assets/javascripts/application.js 文件包含下面几行代码：
  ```
  // import stylesheets
  import '../stylesheets/application.scss';

  // import page scripts
  import './home';
  import './about';
  ```
  
  在应用的 app/assets/javascripts/vendors.js 文件包含下面几行代码：
  ```
  // import Third-party libraries
  import $ from 'jquery';
  import _ from 'lodash';
  ```

  
  在 JavaScript 文件中，主要分为以下几个部分按照从上到下的顺序处理的：

  * 引入应用的样式
  * 引入第三方库
  * 引入业务模块


---

## Routing

简单演示约定

```
import Router from 'koa-router';
import home from '../controller/home';
import about from '../controller/about';

const appRoutes = () => {
  // TODO: 添加前缀会导致静态资源无法加载
  const router = new Router({
    prefix: '/test',
  });

  router
    .get('/', home)
    .get('/about', about);

  return router;
};

export default appRoutes;


```

---

## Eslint

项目遵循 `eslint-egg` 规则；在开发模式下进行 eslint watching，它可以有效的提示你对应的代码是否符合约定规则。

![eslint watching](http://7xlanz.com1.z0.glb.clouddn.com/eslint.png)

---

## pre-commit

`pre-commit` 是一个 `git` 的勾子，它可以确保你在提交代码前需要通过你预设的相关约定；在脚手架中主要用来确保在你提交代码之前必须先通过所有的 `Eslint` 检查，否则不能提交。

![pre-commit](http://7xr387.com1.z0.glb.clouddn.com/pre-commit.png)

---

## Base configuration
  * Copy images
  * Sass compile
  * Generate html
  * Expose global
  * Define plugin
  * Assets webpack plugin
  
---

## In Development mode
  * HOT
  * File watching
  * Eslint watching
  * Pre commit

---

## In Production mode
  * Uglify javascript
  * Extract stylesheets
  * Extract the common file
  * Eslint watch
  * Bundle file analyzer 
  * Static file md5
  
![BundleAnalyzerPlugin](http://7xr387.com1.z0.glb.clouddn.com/webpack-bundle-analyzer.png)

---

## Mount
需求：如何在一个域名下根据项目名称作为前缀，同时挂载多个 web 应用。

例如：
```
根域名：http://www.upchina.com/

A 应用：http://www.upchina.com/A

B 应用：http://www.upchina.com/B

C 应用：http://www.upchina.com/C
```

解决方案：通过 Mount 解决，其思想是把整个应用当作一个中间件，在 `mount` 内修改应用的 `path`，然后再次创建一个新的应用，将 mount 中间件传递
```
import Koa from 'koa'
import mount from 'mount'
import router from 'router'

// 传递给 mount 
const a = new Koa()
a.use(router().routes())

// app
const app = new Koa()
app.use(mount('/m', a))

app.listen(3001)
```

**注意**
* 使用 Mount 只能用相对路径
* 可以代理整个应用，也可以只代理某个路由

---

## TODO
- [ ] Repeat compile error
- [ ] ...



