1. 创建mpvue项目
   （1）通过vue创建模版。
   * vue init mpvue/mpvue-quickstart 自定义项目名
   注意：npm run dev 相当于npm run dev:wx  参考package.json->scripts ： start和dev等价
   （2）将创建好的模版导入微信开发工具。
   （3）目录结构说明
   * project.config.json: 和微信小程序等同配置appid、代码主目录、以及边缘选项等。
   * static目录：存放小程序本地静态资源。可用通过相对路径或绝对路径进行访问。绝对”/static/“。
   * bind目录：项目打包的nodejs脚本和webpack配置文件。
   * config目录：包含了用于开发和生产环境下的不同配置，dev.env.js用于开发环境，prod.env.js用于生产环境。
          引用：process.env.属性 
	   eg：const baseURL = process.env.API_BASE_URL
		wx.request({
	           url: `${baseURL}/products`
		})
   * main.js + App.vue:是入口文件，相当于微信小程序app.json + app.js。微信的app.json配置页面文件路径配置、窗口的全局样式信 
                       息、底部选项卡式菜单栏的配置，以及一些小程序网络超时的配置，在mpvue中配置在app.json中（格式完全一样）。
		       也可以配置在main.json中，在文件下面添加如下：
		       eg：export default {
 				/ 这部分相当于原生小程序的 app.json
 				config: {
 				 pages: [],
 				 window: {
 				   backgroundTextStyle: 'light',
 				   navigationBarBackgroundColor: '#fff',
 				   navigationBarTitleText: '第一个小程序',
 				   navigationBarTextStyle: 'black'
 				 }
 			 }
 		       暂未证实是否版本原因：二这配置存在版本限制，使用对应版本支持的格式。
     * app.vue可以编写小程序的生命周期，等同微信小程序app.js中生命周期处理。
     * main.js：引入的app.vue。 并对其设置了mpType的属性值，其值为“app”。这个值是为了与后面要讲的小程序页面组件所区分开来，因为 
                小程序页面组件和这个App.vue组件的写法和引入方式是一致的，为了区分两者，需要设置mpType值。引入这个App.vue组件 
                后，会用它作为参数来创建一个Vue的实例，并调用$mount()方法加载。代码如下：
 		import App from './App'；
		App.mpType = 'app'；
		const app = new Vue(App)；
		app.$mount()；
     （4）新建页面：必须创建***.vue,main.js
                 一个用于实现页面主体功能的index.vue组件，另一个则用于将这个页面组件生成Vue实例并加载的main.js。以后的每一个 
                 mpvue页面组件都会拥有这样的结构。
		 main.js代码：引入***.vue。创建vue；
			import Vue from 'vue'
			mport App from './index'
	
			onst app = new Vue(App)
			pp.$mount()
		 页面级别的配置：一：在main.js配置：
			export default {
				config: {
				  // 注意，页面级可配置属性相当于只是`src/main.js`中配置里的`window`部分
				     "navigationBarTitleText": "文章列表页面"
				  	}
				}
			       二：创建main.json: 结构同小程序
				{
				   "navigationBarTitleText": "文章列表页面"
				}
		  暂未证实是否版本原因：二这配置存在版本限制，使用对应版本支持的格式。
      （5）使用自定义组件：vant weapp、iview weapp。。。。
          下载组件库：官网下或npm下。  下载之后找到目录下dist。将dist目录下代码copy到static目录（一定要是static，也可以选择性 
          copy组件）。 eg：copy 到 /static/vant下。
	  声明页面使用组件：
	  eg：现在我要在src/pages/index/index.vue中使用iView中的i-button组件，那么就先要在src/pages/index/main.json（如 
              果没有该文件，则新建一个）中进行如下配置：
		{
		 "usingComponents": {
		   "i-button": "../../static/iview/button/index"
		}
		使用同微信小程序。

	注意：不可以用router和axios
	在Vue开发Web应用的时候，通常使用vue-router来进行页面路由。但是在mpvue小程序开发中，不能用这种方式，请使用<a>标签和小程序原生API wx.navigateTo等来做路由功能。
	还有就是请求后端数据，我们通常在Web开发中使用axios等ajax库来实现，但是在小程序开发中也是不能用的，也请使用小程序的原生API wx.request等来进行。
          