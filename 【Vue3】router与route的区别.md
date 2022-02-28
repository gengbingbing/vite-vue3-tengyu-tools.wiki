# 一、router与route的区别
1、router是VueRouter的一个对象，通过Vue.use(VueRouter)和VueRouter构造函数得到一个router的实例对象，这个对象中是一个全局的对象，他包含了所有的路由包含了许多关键的对象和属性。可以用来跳转。

2、route是一个跳转的路由对象，每一个路由都会有一个route对象，是一个局部的对象，可以获取对应的name,path,params,query等

```
import { useRouter, useRoute } from "vue-router";
const router = useRouter();
const route = useRoute()
const { name, path, params, query } = route
router.push('/')
```

# 二、Vue3路由创建
```
import { createRouter, createWebHashHistory } from "vue-router";
const routes = [
    {
        path: '/login',
        name: '登录',
        hidden: true,
        meta: {
            title: '登录',
            icon: ''
        },
        component: () => import('@/pages/login/index.vue')
    }
]

const router = createRouter({
    history: createWebHashHistory(),
    routes
})

export default router 
```
# 三、路由钩子函数
```
// 添加路由权限校验
router.beforeEach(async (to, from,next) => {
    let token = getToken()
    if(to.path === '/login') {
        next()
    }
    if(!token){
        next('/login')
    } else {
        next()
    }
    // next()
    return true
})

router.afterEach(() => {
    // ...
})
```
