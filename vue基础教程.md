## 环境搭建

### 安装node（node.js v11以上版本）

### 安装vue

`cnpm install vue`

### 安装vue-cli

vue-cli是官方的脚手架工具，可以快速搭建项目。

`cnpm install -g @vue/cli`

### 创建一个项目

`vue create demo`

命令行创建，选择插件（建议取消eslint）

`vue ui` 

可视化界面创建项目，选择插件

### 运行项目

`npm run serve`

不一定是serve，我们采用cli4版本，默认serve，cli2默认dev，可自己配置。

访问localhost:8080。

### 项目打包

`npm run build`

在默认配置下会在根目录生成一个dist文件夹，里面包含了static文件夹和index.html文件。

## vue开发

### 文件目录结构

### webpack配置

在根目录下新建vue.config.js。
```js
const path = require('path');

function resolve(dir) {
    return path.join(__dirname, dir)
}

module.exports = {
    lintOnSave: true,
    chainWebpack: (config) => {    //配置路径别名
        config.resolve.alias
            .set('@', resolve('src'))
    },
    pages: {
        index: {
            entry: 'src/main.js',
            template: 'index.html',
        }
    },
    devServer: {                 //设置代理
        proxy: {
            '/api/': {
                target: 'http://localhost:8098',    //后台服务IP地址
                changeOrigin: true,
                pathRewrite: {
                    '^/api': '/'                    //url填入 /api + 后台提供接口
                }
            }
        },
    },
}
```

安装axios

`npm install axios --save-dev`

在src/main.js添加
```js
import axios from "axios";

Vue.prototype.$http = axios;
```
### 添加路由拦截和导航守卫

路由拦截：拦截401和403错误，并跳入登录页。

在main.js里添加
```js
axios.interceptors.response.use(
	response => {
		return response;
	},
	error => {
		if (error.response) {
			switch (error.response.status) {
				case 401:
					router.replace({
						path: '/401',// token失效
					});
					break;
				case 403:
					router.replace({
						path: '/403',// 无权限访问
					});
					break;
			}
		}
		return Promise.reject(error.response.data)
	});
```
导航守卫：未登录拦截首页加载

在main.vue里添加
```js
beforeRouteEnter(to, from, next) {
    axios.get('/api/security/current') //一般为获取用户信息接口
        .then((response) => {
            if (response.status === 200) {
                next(true);
            } else {
                next(false)
            // 这里前端推送错误消息
            };
        }, (error) => {
            next(false);
        })
    },
```
### vue文件结构
```vue
<template>
    <div>
        {{url | capitalize}}
        这里写html代码，但是最外层只能有一个div。

    </div>
</template>
<script>
    export default {
        name: "demo", //只有作为组件选项时起作用
        components: {},// 引用组件声明
        props: { 
            // 父组件传参定义
            dataset: {
                // 传参类型
                type: [Object, Array],
                // 默认传参
                default: function() {
                    return [];
                },
            }
        },
        computed: mapState([]),//计算属性
        mixins: [mixin],// 混入
        data() { //定义变量
            return {
                url: "api/demo",
                dataList: []
            }
        },
        filters: {
            capitalize: function (value) {
            }
        },
        created() { //在页面dom结构创建之前执行
            this.loadData();
        },
        mounted() { //在页面dom结构创建完毕之后执行
            this.dataChange();
        },
        methods: { //定义方法
            loadData() {
                this.$http.get(this.url).then(res => { //这里一定要用箭头函数，不让this的指向会有问题
                    this.dataList = res.data; //在页面F12调试中，this是无效的，但页面可以正常运行，如需要调试可以在前面定义 let that = this来调试
                    this.dataList.forEach(element => {
                        element.url = this.url;
                    });
                }).catch(err => {
                    console.log(err.data);
                })
            },
            dataChange() {

            }
        },
        watch: {
            // 如果 `url` 发生改变，这个函数就会运行
            url: function (new, old) {
                this.loadData();
            }
        },
    }
</script>
<style>
</style>
```
### vue明明规范
 views 文件夹下面是由 以页面为单位的 vue 文件 或者 模块文件夹 组成的，放在 src 目录之下，与 components、assets 同级。
 views 下的文件夹命名:
 ```text
1.views 下面的文件夹代表着模块的名字
2.由名词组成（car、order、cart）
3.单词只能有一个（good: car order cart）（bad: carInfo carpage）
4.尽量是名词（good: car）（bad: greet good）
5.以小写开头（good: car）（bad: Car）
 ```
views 下的 vue 文件命名:
```text
1.views 下面的 vue 文件代表着页面的名字
2.放在模块文件夹之下，尽量是名词
3.大写开头，开头的单词就是所属模块名字（CarDetail、CarEdit、CarList）
4.名字至少两个单词（good: CarDetail）（bad: Car）
5.常用结尾单词有（Detail、Edit、List、Info、Report）
6.以 Item 结尾的代表着组件（CarListItem、CarInfoItem）
```
Vue 组件的命名:
```text
1.组件名必须避免使用Vue保留标签名（包括HTML标签和Vue内部标签）,应该始终是多个单词,且必须使用pascal命名法，如TodoItem
2.引用组件时禁止使用别名，组件文件和组件使用相同的名字
3.基础组件名:应用特定样式和约定的基础组件 (也就是展示类的、无逻辑的或无状态的组件) 应该全部以一个特定的前缀开头，比如 VButton,VTable
4.单例组件名:只应该拥有单个活跃实例的组件应该以 The 前缀命名，以示其唯一性，比如 TheHeader,TheSidebar
5.紧密耦合的组件名:和父组件紧密耦合的子组件应该以父组件名作为前缀命名
6.组件标签使用 kebab-case 命名如VButton使用 {{buttonHtml}}
```
Vue 项目中的其他命名规则:
```text
1.Store 中的Module 使用 camel 命名
2.Store 中的Mutation 使用全部大写的下划线命名法(常量命名法则)
3.Store 中的state/getters/action 使用 camel 命名
4.prop 的定义应该尽量详细，至少需要指定其类型
5.在声明 prop 的时候，其命名应该始终使用 camelCase，而在模板和 JSX 中应该始终使用 kebab-case
6.总是用 key 配合 v-for
7.永远不要把 v-if 和 v-for 同时用在同一个元素上
8.前端路由路径使用全小写命名法
```

JS变量命名:
```text
1.变量名、参数名、函数名、方法/属性、命名空间：必须使用camel命名法
2.私有（保护）成员：必须以下划线_开头
3.常量名、枚举的属性：必须使用全部大写的下划线命名法，如IS_DEBUG_ENABLED
4.类名、枚举名：必须使用pascal命名法(ts暂时不涉及)
5.语义：命名同时还需要关注语义，如：变量名应当使用名词，boolean类型的应当使用is、has等起头,表示其类型
```
CSS变量命名:
```text
1.css 文件名必须使用小写字母
2.选择器必须单词全字母小写,多个单词情况下使用中划线分割
3.class选择器必须代表相应模块或部件的内容或功能，不得以样式信息进行命名
4.id 选择器必须保证页面唯一
5.同一页面，应避免使用相同的 name 与 id
```
## vue语法

### v-bind

双大括号赋值不能用于设置标签属性

绑定变量
```html
<span v-bind:title="message"></span>
```
可简写成
```html
<span :title="message"></span>
```
在一些插件中，有时候为了方便直接赋值，则除了字符串，布尔值和数字都要加上:

### v-on

绑定函数
```html
<button v-on:click="reverseMessage"></button>
```
可简写成
```html
<button @click="reverseMessage"></button>
```

input框有2个事件，input和change，input在输入时触发，change在失焦的时候触发

事件修饰符
```html
<!-- 阻止单击事件继续传播 -->
<a v-on:click.stop="doThis"></a>

<!-- 提交事件不再重载页面 -->
<!-- prevent 拦截默认事件 -->
<form v-on:submit.prevent="onSubmit"></form>

<!-- 修饰符可以串联 -->
<a v-on:click.stop.prevent="doThat"></a>

<!-- 只有修饰符 -->
<form v-on:submit.prevent></form>

<!-- 只有修饰符 -->
.native

<!-- 添加事件监听器时使用事件捕获模式 -->
<!-- 即元素自身触发的事件先在此处处理，然后才交由内部元素进行处理 -->
<div v-on:click.capture="doThis">...</div>

<!-- 只当在 event.target 是当前元素自身时触发处理函数 -->
<!-- 即事件不是从内部元素触发的 -->
<div v-on:click.self="doThat">...</div>

<!-- 点击事件将只会触发一次 -->
<a v-on:click.once="doThis"></a>

<!-- 滚动事件的默认行为 (即滚动行为) 将会立即触发 -->
<!-- 而不会等待 `onScroll` 完成  -->
<!-- 这其中包含 `event.preventDefault()` 的情况 -->
<div v-on:scroll.passive="onScroll">...</div>
```
按键修饰符

在监听键盘事件时，我们经常需要检查常见的键值。Vue 允许为 v-on 在监听键盘事件时添加按键修饰符：
```html
<!-- 只有在 `keyCode` 是 13 时调用 `vm.submit()` -->
<input v-on:keyup.13="submit">
```
记住所有的 keyCode 比较困难，所以 Vue 为最常用的按键提供了别名：
```html
<!-- 同上 -->
<input v-on:keyup.enter="submit">

<!-- 缩写语法 -->
<input @keyup.enter="submit">
```
全部的按键别名：
```text
.enter
.tab
.delete (捕获“删除”和“退格”键)
.esc
.space
.up
.down
.left
.right
```
系统修饰符(使用时请注意操作系统)
```
.ctrl
.alt
.shift
.meta
```
.exact 修饰符
exact 修饰符允许你控制由精确的系统修饰符组合触发的事件。

```html
<!-- 即使 Alt 或 Shift 被一同按下时也会触发 -->
<button @click.ctrl="onClick">A</button>

<!-- 有且只有 Ctrl 被按下的时候才触发 -->
<button @click.ctrl.exact="onCtrlClick">A</button>

<!-- 没有任何系统修饰符被按下的时候才触发 -->
<button @click.exact="onClick">A</button>
```

鼠标修饰符
```
.left
.right
.middle
```
有些按键（`.esc`以及所有的方向键）在IE9中有不同`key`,如果想支持IE9内置别名应该是首选
可以通过全局 config.keyCodes 对象自定义按键修饰符别名：
```js
// 可以使用 `v-on:keyup.f1`
Vue.config.keyCodes.f1 = 112
### v-if,v-else,v-else-if
```html
<div v-if="type === 'A'">
  A
</div>
<div v-else-if="type === 'B'">
  B
</div>
<div v-else-if="type === 'C'">
  C
</div>
<div v-else>
  Not A/B/C
</div>
```
### v-show
这里推荐使用v-if，因为它并没有作用域的问题，而v-show只是简单的切换dom的display属性，渲染页面会造成闪烁。

### v-for

带上索引
```html
<ul>
    <li v-for="(item, index) in items"></li>
</ul>
```
迭代对象
```html
<ul id="v-for-object" class="demo">
    <li v-for="value in object">
        {{ value }}
    </li>
</ul>
```
或者
```html
<div v-for="(value, key) in object">
    {{ key }}: {{ value }}
</div>
```
或者
```html
<div v-for="(value, key, index) in object">
    {{ index }}. {{ key }}: {{ value }}
</div>
```
防止重复渲染,类似ng-repeat后面加上track by $index
```html
<div v-for="item in items" :key="item.id">
    <!-- 内容 -->
</div>
```
和template，v-if一起使用
```html
<ul>
    <template v-for="item in items">
        <li>{{ item.msg }}</li>
        <li class="divider" role="presentation"></li>
    </template>
</ul>
```
在这里面template是一个无意义标签，有时候可以搭配v-if渲染一些复杂的dom

### v-model

用法与ng-model基本一致

修饰符
```html
<!-- 在“change”时而非“input”时更新 -->
<input v-model.lazy="msg" >
<!-- 自动将用户的输入值转为数值类型 -->
<input v-model.number="age" type="number">
<!-- 自动过滤用户输入的首尾空白字符 -->
<input v-model.trim="msg">
```

### 自定义组件

自定义组件与angular自定义指令相像
```vue
<custom-input
    v-bind:value="searchText"
    v-on:input="searchText = $event"
></custom-input>
Vue.component('custom-input', {
    props: ['value'],
    template: `
        <input
            v-bind:value="value"
            v-on:input="$emit('input', $event.target.value)"
        >
    `
})
```
 ###插槽
从模板种类的角度来分，其实都可以分为`非插槽模板`和`插槽模板`两大类。
非插槽模板指的是html模板，指的是`div、span、ul、table`这些，非插槽模板的显示与隐藏以及怎样显示由插件自身控制；`插槽模板是slot，它是一个空壳子，因为它显示与隐藏以及最后用什么样的html模板显示由父组件控制。但是插槽显示的位置确由子组件自身决定，slot写在组件template的哪块，父组件传过来的模板将来就显示在哪块`。

#### 单个插槽|默认插槽|匿名插槽
首先是单个插槽，单个插槽是vue的官方叫法，但是其实也可以叫它默认插槽，或者与具名插槽相对，我们可以叫它匿名插槽。因为它不用设置name属性。
例：
子组件
```html
<template>
    <div class="child">
        <h3>这里是子组件</h3>
        <!-- 子组件控制显示位置 -->
        <slot></slot>
    </div>
</template>
```
父组件
```html
<template>
    <div class="father">
        <h3>这里是父组件</h3>
        <child>
            <!-- 父组件控制显示内容 -->
            <div class="tmpl">
              <span>菜单1</span>
              <span>菜单2</span>
              <span>菜单3</span>
              <span>菜单4</span>
              <span>菜单5</span>
              <span>菜单6</span>
            </div>
        </child>
    </div>
</template>

```



#### 具名插槽
匿名插槽没有name属性，所以是匿名插槽，那么，插槽加了name属性，就变成了具名插槽。具名插槽可以在一个组件中出现N次。出现在不同的位置。下面的例子，就是一个有两个具名插槽和单个插槽的组件，这三个插槽被父组件用同一套css样式显示了出来，不同的是内容上略有区别。
子组件：
```html
<template>
  <div class="child">
    // 具名插槽
    <slot name="up"></slot>
    <h3>这里是子组件</h3>
    // 具名插槽
    <slot name="down"></slot>
    // 匿名插槽
    <slot></slot>
  </div>
</template>
```
父组件：
```html
<template>
  <div class="father">
    <h3>这里是父组件</h3>
    <child>
      <div class="tmpl" slot="up">
        <span>菜单1</span>
        <span>菜单2</span>
        <span>菜单3</span>
        <span>菜单4</span>
        <span>菜单5</span>
        <span>菜单6</span>
      </div>
      <div class="tmpl" slot="down">
        <span>菜单-1</span>
        <span>菜单-2</span>
        <span>菜单-3</span>
        <span>菜单-4</span>
        <span>菜单-5</span>
        <span>菜单-6</span>
      </div>
      <div class="tmpl">
        <span>菜单->1</span>
        <span>菜单->2</span>
        <span>菜单->3</span>
        <span>菜单->4</span>
        <span>菜单->5</span>
        <span>菜单->6</span>
      </div>
    </child>
  </div>
</template>
```
#### 作用域插槽 | 带数据的插槽
最后，就是我们的作用域插槽。这个稍微难理解一点。官方叫它作用域插槽，实际上，对比前面两种插槽，我们可以叫它带数据的插槽。什么意思呢，就是前面两种，都是在组件的template里面写
```html
匿名插槽
<slot></slot>
具名插槽
<slot name="up"></slot>
```
但是`作用域插槽要求，在slot上面绑定数据`。也就是你得写成大概下面这个样子。

子组件
```vue
<template>
   <div class="child">
 
     <h3>这里是子组件</h3>
     // 作用域插槽
     <slot  :data="data"></slot>
   </div>
 </template>
 
  export default {
     data: function(){
       return {
         data: ['zhangsan','lisi','wanwu','zhaoliu','tianqi','xiaoba']
       }
     }
 }
```
```vue
<template>
  <div class="father">
    <h3>这里是父组件</h3>
    <!--第一次使用：用flex展示数据-->
    <child>
      <template slot-scope="user">
        <div class="tmpl">
          <span v-for="item in user.data">{{item}}</span>
        </div>
      </template>

    </child>

    <!--第二次使用：用列表展示数据-->
    <child>
      <template slot-scope="user">
        <ul>
          <li v-for="item in user.data">{{item}}</li>
        </ul>
      </template>

    </child>

    <!--第三次使用：直接显示数据-->
    <child>
      <template slot-scope="user">
       {{user.data}}
      </template>

    </child>

    <!--第四次使用：不使用其提供的数据, 作用域插槽退变成匿名插槽-->
    <child>
      我就是模板
    </child>
  </div>
</template>
```
[查看详细](https://segmentfault.com/a/1190000012996217)

### 动画
```vue
<div id="demo">
    <button v-on:click="show = !show">
        Toggle
    </button>
    <transition name="fade">
        <p v-if="show">hello</p>
    </transition>
</div>
```
```scss
.fade-enter-active, .fade-leave-active {
    transition: opacity .5s;
    animation: bounce-in .5s;
}
.fade-enter, .fade-leave-to /* .fade-leave-active below version 2.1.8 */ {
    opacity: 0;
}
@keyframes bounce-in {
    0% {
        transform: scale(0);
    }
    50% {
        transform: scale(1.5);
    }
    100% {
        transform: scale(1);
    }
}
```
在进入/离开的过渡中，会有 6 个 class 切换。

`v-enter`：定义进入过渡的开始状态。在元素被插入之前生效，在元素被插入之后的下一帧移除。

`v-enter-active`：定义进入过渡生效时的状态。在整个进入过渡的阶段中应用，在元素被插入之前生效，在过渡/动画完成之后移除。这个类可以被用来定义进入过渡的过程时间，延迟和曲线函数。

`v-enter-to`: 2.1.8版及以上 定义进入过渡的结束状态。在元素被插入之后下一帧生效 (与此同时 v-enter 被移除)，在过渡/动画完成之后移除。

`v-leave`: 定义离开过渡的开始状态。在离开过渡被触发时立刻生效，下一帧被移除。

`v-leave-active`：定义离开过渡生效时的状态。在整个离开过渡的阶段中应用，在离开过渡被触发时立刻生效，在过渡/动画完成之后移除。这个类可以被用来定义离开过渡的过程时间，延迟和曲线函数。

`v-leave-to`: 2.1.8版及以上 定义离开过渡的结束状态。在离开过渡被触发之后下一帧生效 (与此同时 v-leave 被删除)，在过渡/动画完成之后移除。

## vuex

vuex是一个状态管理工具
```js
const store = new Vuex.Store({
    state: {
        count: 0
    },
    mutations: {
        increment (state) {
            state.count++
        }
    }
})
```
### state

全局变量对象

调用变量
```js
const Counter = {
    template: `<div>{{ count }}</div>`,
    computed: {
        count () {
            return this.$store.state.count
        }
    }
}
```
或者使用辅助函数mapState
```js
import { mapState } from 'vuex'

export default {
    // ...
    computed: mapState({
    // 箭头函数可使代码更简练
        count: state => state.count,
        
        // 传字符串参数 'count' 等同于 `state => state.count`
        countAlias: 'count',
        
        // 为了能够使用 `this` 获取局部状态，必须使用常规函数
        countPlusLocalState (state) {
            return state.count + this.localCount
        }
    })
}
//简单点就是
computed: mapState([
    // 映射 this.count 为 store.state.count
    'count'
])
```
### getter

vuex的计算属性
```js
const store = new Vuex.Store({
    state: {
        todos: [
            { id: 1, text: '...', done: true },
            { id: 2, text: '...', done: false }
        ]
    },
    getters: {
        doneTodos: state => {
            return state.todos.filter(todo => todo.done)
        }
    }
})
```
调用同state一样或者使用辅助函数mapGetters

### Mutation

更改state中的值
```js
const store = new Vuex.Store({
    state: {
        count: 1
    },
    mutations: {
        increment (state,{}) {
      // 变更状态
            state.count++
        }
    }
})
```
调用

`store.commit('increment', {})`

在页面组件中

`this.$store.commit('GET_ROUTE_NAME', '');`

或者使用mapMutations辅助函数(...对象展开运算符)

```js
import { mapMutations } from 'vuex'

export default {
// ...
    methods: {
        ...mapMutations([
            'increment', // 将 `this.increment()` 映射为 `this.$store.commit('increment')`
            
            // `mapMutations` 也支持载荷：
            'incrementBy' // 将 `this.incrementBy(amount)` 映射为 `this.$store.commit('incrementBy', amount)`
        ]),
        ...mapMutations({
            add: 'increment' // 将 `this.add()` 映射为 `this.$store.commit('increment')`
        })
    }
}
```
### action

Action 类似于 mutation，不同在于：

Action 提交的是 mutation，而不是直接变更状态。

Action 可以包含任意异步操作。

调用
```js
this.$store.dispatch('xxx')
```
或者同上使用mapActions辅助函数

通常可以用来获取全局的信息，比如获取当前登录用户。
```js
export default {

	async getUserInfo({
		commit,
		state
	}) {
		let res = (await axios.get('/api/security/current')).data;
		commit(GET_USERINFO, res)
	},
}
```
async/await,promise等，可以自行了解。在某些逻辑中很好用。

### module

可以使用多个store
```js
const moduleA = {
  state: { ... },
  mutations: { ... },
  actions: { ... },
  getters: { ... }
}

const moduleB = {
  state: { ... },
  mutations: { ... },
  actions: { ... }
}

const store = new Vuex.Store({
  modules: {
    a: moduleA,
    b: moduleB
  }
})

store.state.a // -> moduleA 的状态
store.state.b // -> moduleB 的状态
```
## Vue Router

页面视图

```html
<router-view></router-view>
```

等价于`ui-view`

跳转
```html
<router-link to="/foo">Go to Foo</router-link>
```
或者
```js
this.$router.push({
	path: '/home/purchasePlan/planJournal',
	query: {
		id: item.id
	}
});
```
或者`router.replace`顾名思义替换，在history中不会有记录

或者`router.go(n)`向前或向后几步

在跳转中，如果路由设置了name，也可以用name替代path

定义路由
```js
import Vue from 'vue'
import Router from 'vue-router'
import login from './views/login.vue'

Vue.use(Router)

export default new Router({
	routes: [{
			path: '',
			redirect: '/main',
		},
		{
			path: '/login',
			component: login,
		},
		{ //懒加载
			path: '/main',
			meta: {
				title: 'demo'
			},
			component: () =>
				import ('./views/main/main.vue'),
			children: [{
					path: '',
					redirect: 'user',
				},
				{
					path: 'user',
					component: () =>
						import ('./views/user.vue')
				}, {
					path: 'role',
					component: () =>
						import ('./views/role.vue')
				}
			]
		}
	]
})
```
我们可以在任何组件内通过`this.$router`访问路由器，也可以通过`this.$route`访问当前路由
```js
export default {
    computed: {
        username () {
          // 我们很快就会看到 `params` 是什么
            return this.$route.params.username
        }
    },
    methods: {
        goBack () {
            window.history.length > 1? this.$router.go(-1):this.$router.push('/')
        }
    }
}
```
`this.$router.go(-1)`直接返回上一级路由，相当于浏览器中的后退

注意：一个是route，一个是router。

路由传参

`params`

需要在路由后面配置,例如`/:id`

调用`this.$route.params.id`

`query`

不需要路由配置，路由会显示为`?id=`

调用`this.$route.params.query`

## UI框架

[iview](https://www.iviewui.com/docs/guide/install)

[element-ui](http://element-cn.eleme.io/#/zh-CN/component/installation)

以iview为主，有些组件可以使用element，都支持按需加载，可以混着用

## vue相关链接

[官方教程](https://cn.vuejs.org/v2/guide/)

[官方API](https://cn.vuejs.org/v2/api/)
