## 项目概括:
移动端页面, React 实现, Webpack 打包

## 现状:
15个功能性页面
主要源码体积:
  - `248kb`, routers, pages, redux
  - `151kb`, components
  - `65kb`, libs

除去使用到的插件, 共计: `464kb`

编译生产环境代码后:
- css: `51kb`
- js vendor.js: `639kb`
- js app: `363kb`

经过[package.json analyse](http://webpack.github.io/analyse)分析,
主要体积出现在外部插件上(moment, swiper, async)

## 参考
- [webpack打包bundle.js体积大小优化](https://github.com/youngwind/blog/issues/65)
- [webpack打包分析与性能优化](https://github.com/hawx1993/tech-blog/issues/3)
- [常用 webpack 配置统计结果](https://juejin.im/entry/591bf780a22b9d00583e233c)
- [升级Webpack2](http://www.aliued.com/?p=4060)