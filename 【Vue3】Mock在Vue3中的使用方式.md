## 1、下载mockjs插件
```
npm i mockjs -d -s
```

## 2、src下创建mock目录，添加index.js文件
```
import Mock from 'mockjs'
 
Mock.mock('/login', 'post', (request) => {
    let body = JSON.parse(request.body)
    if(body.userName === 'admin' && body.userPass === 'admin123') {
        return {
            code: 200,
            data: {
                message: '登陆成功'
            }
        }
    } else {
        return {
            code: 204,
            data: {
                message: '密码/账号不对~'
            }
        }
    }
})
```

## 3、在main.js文件中引入
```
import './mock/index'
```

## 4、使用我们的mock数据，请求
```
import axios from '@/utils/service'

function login(userInfo) {
    return axios({
        url: '/login',
        method: 'post',
        data: userInfo
    })
}

export {
    login
}
```

