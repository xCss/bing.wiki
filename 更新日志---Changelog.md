## 2016-11-17
#### What's New
 - 新增`/v1`接口对分页的支持，参数：{`p`,`size`}

## 2016-11-17  
#### What's New
 - [x] 重写`/v1`接口，新增可自定义图片宽高、可选择返回从今日起第n天前的数据
 - [x] 重写`/v1/rand`接口，新增可以定义图片宽高、可选择返回从今日起第n天前的数据
 - [x] 新增`高斯模糊`接口`/v1/blur`，可自定义图片宽高(`限`)

更多详情，请点击 [ReadMe](https://github.com/xCss/bing/blob/master/readme.md)


-----------------------------------------------------

## 2016-11-07
 - [x] 开放`v1`接口，默认返回当日的`JSON`数据，支持请求`GET/POST and JSONP` 。请求地址：http://bing.ioliu.cn/v1  
 - [x] 开放`v1/rand`接口，默认返回随机的图片(1920x1080)，后期将支持`自定义缩放分辨率`。请求地址：http://bing.ioliu.cn/v1/rand

##### `v1`接口`JSON`数据格式：
```json
{
"id": 256,
"title": "凝固的冰河",
"attribute": "中国，九寨沟县",
"description": "冬的到来总是会伴随着静谧，就像被冰封的溪流和湖泊，就连大家的喧闹都被冻掉了几分。日渐下降的气温仿佛在向我们传达，秋的绚丽已经被纯洁的冬取代，我们喜欢的雪就快要降临了。从今天起，我们将挥别彩色的秋，踏入冬世界的大门。",
"startdate": "20161106",
"enddate": "20161107",
"fullstartdate": "201611061600",
"url": "http://s.cn.bing.net/az/hprichbg/rb/IcyWaterfull_ZH-CN13699207169_1920x1080.jpg",
"urlbase": "/az/hprichbg/rb/IcyWaterfull_ZH-CN13699207169",
"copyright": "【今日立冬】一条被冰冻“定格”了的小溪，九寨沟县，四川省 (© Jin Xing/Moment/Getty Images)",
"copyrightlink": "http://www.bing.com/search?q=%E7%AB%8B%E5%86%AC&form=hpcapt&mkt=zh-cn",
"hsh": "48cfc7ef2bde376b86c6bd4fbd0770b5",
"qiniu_url": "IcyWaterfull_ZH-CN13699207169",
"longitude": "103.6658684",
"latitude": "33.303305",
"city": "九寨沟县",
"country": "中国",
"continent": "亚洲",
"thumbnail_pic": "http://ww4.sinaimg.cn/thumbnail/006qRazejw1f9j58vayn2j30sg0g0dk4.jpg",
"bmiddle_pic": "http://ww4.sinaimg.cn/bmiddle/006qRazejw1f9j58vayn2j30sg0g0dk4.jpg",
"original_pic": "http://ww4.sinaimg.cn/large/006qRazejw1f9j58vayn2j30sg0g0dk4.jpg",
"weibo": 1
}
```
##### `v1`接口`JSONP`数据格式(`?callback=x`)：
```js
/**/ typeof x === 'function' && x({"id":256,"title":"凝固的冰河","attribute":"中国，九寨沟县","description":"冬的到来总是会伴随着静谧，就像被冰封的溪流和湖泊，就连大家的喧闹都被冻掉了几分。日渐下降的气温仿佛在向我们传达，秋的绚丽已经被纯洁的冬取代，我们喜欢的雪就快要降临了。从今天起，我们将挥别彩色的秋，踏入冬世界的大门。","startdate":"20161106","enddate":"20161107","fullstartdate":"201611061600","url":"http://s.cn.bing.net/az/hprichbg/rb/IcyWaterfull_ZH-CN13699207169_1920x1080.jpg","urlbase":"/az/hprichbg/rb/IcyWaterfull_ZH-CN13699207169","copyright":"【今日立冬】一条被冰冻“定格”了的小溪，九寨沟县，四川省 (© Jin Xing/Moment/Getty Images)","copyrightlink":"http://www.bing.com/search?q=%E7%AB%8B%E5%86%AC&form=hpcapt&mkt=zh-cn","hsh":"48cfc7ef2bde376b86c6bd4fbd0770b5","qiniu_url":"IcyWaterfull_ZH-CN13699207169","longitude":"103.6658684","latitude":"33.303305","city":"九寨沟县","country":"中国","continent":"亚洲","thumbnail_pic":"http://ww4.sinaimg.cn/thumbnail/006qRazejw1f9j58vayn2j30sg0g0dk4.jpg","bmiddle_pic":"http://ww4.sinaimg.cn/bmiddle/006qRazejw1f9j58vayn2j30sg0g0dk4.jpg","original_pic":"http://ww4.sinaimg.cn/large/006qRazejw1f9j58vayn2j30sg0g0dk4.jpg","weibo":1});
```

## 2016-11-01
 - [x] 用Node.js重写了全部代码，并更换网页模板
 - [x] 全自动流程(抓取图片、上传到七牛、发送微博、错误邮件报告)
 - [x] 部署移动到在Docker
 - [ ] 调用Api接口实现 


## 2016-04-22
 - [x] 新增`高斯模糊`图片接口

## 2016-04-09  
 - [x] 每日自动抓取壁纸  
 - [x] 自动上传壁纸到[七牛云存储](https://portal.qiniu.com/signup?code=3lqtwli7mylaq)  
 - [x] 壁纸详情页
 - [x] 分享壁纸到微博  

--------------------------------
## TODO
 - [ ] 每日壁纸自动发送微博



