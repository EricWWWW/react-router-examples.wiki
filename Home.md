## 基本使用
### 涉及知识点
- `Route`组件使用
- `match`对象使用

#### `Route`组件使用
Route组件与Link组件相配合使用
有三种渲染的方式(其中component是最常用的)：

 - Route component
 - Route render
 - Route children
##### component
路由匹配后按照`component`中组件内容来渲染
```
<Route path="/user/:username" component={User}/>

const User = ({ match }) => {
  return <h1>Hello {match.params.username}!</h1>
}
```
##### render: func
render中传一个方法，允许你自己定义规则，更具有灵活性
```
// 方便行内渲染
<Route path="/home" render={() => <div>Home</div>}/>

// 方便包装
const FadingRoute = ({ component: Component, ...rest }) => (
  <Route {...rest} render={props => (
    <FadeIn>
      <Component {...props}/>
    </FadeIn>
  )}/>
)

<FadingRoute path="/cool" component={Something}/>
```