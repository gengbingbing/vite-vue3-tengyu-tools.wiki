# 一、清空控制台的警告信息
在main.js中添加即可
```
// 屏蔽错误信息
app.config.errorHandler = () => null;
// 屏蔽警告信息
app.config.warnHandler = () => null;
```

# 二、console的一些用法
1. 清空控制台信息
```
console.clear()
```
2. 打印表格
```
const myArray = reactive([
  { people: "us", id: 1, name: "A", width: "250px;" },
  { people: "us", id: 2, name: "B", width: "120px;" },
  { people: "us", id: 3, name: "C", width: "350px;" },
  { people: "us", id: 4, name: "D", width: "150px;" },
  { people: "us", id: 5, name: "E", width: "150px;" },
  { people: "us", id: 6, name: "F", width: "150px;" },
  { people: "us", id: 7, name: "G", width: "150px;" },
  { people: "us", id: 8, name: "H", width: "150px;" },
  { people: "us", id: 9, name: "I", width: "150px;" },
  { people: "us", id: 10, name: "G", width: "150px;" },
  { people: "us", id: 11, name: "K", width: "150px;" },
  { people: "us", id: 12, name: "L", width: "150px;" },
  { people: "us", id: 13, name: "M", width: "150px;" },
  { people: "us", id: 14, name: "M", width: "150px;" },
  { people: "us", id: 15, name: "O", width: "150px;" },
]);
console.table(myArray)
```
![image](https://user-images.githubusercontent.com/15809531/155993408-128abc21-d740-4b14-88c5-cf109161f725.png)

3. 添加样式
```
console.info(`%c推荐一个好用的栅格化布局工具-支持拖拽，将内容换成组件，即可实现组件拖拽
Github: https://jbaysolutions.github.io/vue-grid-layout/zh/guide/events.html#gridlayout
`, 'font-size: 26px; color: blue; font-weight: 700;')
```