# 整体目录
```
-src
|--pages
    |--video
      ｜--video1 // 三级页面组件
      ｜--video2
      ｜--video3
    |--workplaces
      ｜--item1
      ｜--item2
    |--index.js
    |--video.js // 二级目录组件
    |--workplace.js 
|--appRouter.js // 一级目录组件
|--index.js//入口文件 
```
## 一级目录组件: appRouter.js //动态配置-体现`data-driven` 思想
```
function AppRouter() {
    let routeConfig =[
      {path:'/',title:'博客首页',exact:true,component:Index},
      {path:'/video/',title:'视频教程',exact:false,component:Video},
      {path:'/workplace/',title:'职场技能',exact:false,component:Workplace}
    ]
    return (
      <Router>
          <div className="mainDiv">
            <div className="leftNav">
              <h3>一级导航</h3>
              <ul>
                {
                  routeConfig.map((item,index)=>{
                    return (<li key={index}> <Link to={item.path}>{item.title}</Link> </li>)
                  })
                }
              </ul>
            </div>           
            <div className="rightMain">
              {
                routeConfig.map((item,index)=>{
                  return (<Route key={index} exact={item.exact} path={item.path}  component={item.component} />)
                })
              }  
            </div>
          </div>
      </Router>
    );
  }
  
export default AppRouter
```
## 二级目录组件: video.js
```
function Video () {
    return (
        <div>
            <div className='topNav' >
                <ul>
                    <li><Link to='/video/reactPage'>React Course</Link></li>
                    <li><Link to='/video/flutterPage'>Flutter Course</Link></li>
                    <li><Link to='/video/vuePage'>Vue Course</Link></li>
                </ul>
                <div className='VideoComtent'>
                    <h3>video content</h3>
                    <Route path='/video/reactPage' component={ReactPage}></Route>
                    <Route path='/video/flutterPage' component={FlutterPage}></Route>
                    <Route path='/video/vuePage' component={VuePage}></Route>
                </div>
            </div>
        </div>
    )
}

export default Video
```
