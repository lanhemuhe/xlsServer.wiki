Welcome to the xlsServer wiki!

## 主要功能
   * 根据Excel文件模板，获取json、xml等格式的对应Excel数据。
   Excel模板制作可参看下图：
![](https://raw.githubusercontent.com/lanhemuhe/xlsServer/abe32d8d63e7baee94c1c4df28addc0926c125af/src/main/resources/static/img/tips.jpg)

## 服务调用方法
   
* 通过http请求调用，具体接口调用顺序与参数参见
   ![](https://raw.githubusercontent.com/lanhemuhe/resource/395e49914bf0d4feba40aee98a00e1c8e59ae513/img/xls%E7%94%A8%E6%B3%95%E7%A4%BA%E4%BE%8B.png)

## 主要技术
   * 数据持久化(模板配置信息)：MySQL、JPA
   * Excel读写：dom4j    
   * 控制层：spring-boot-web   
   * 示例展示页面：thymeleaf、ajax

## 注意事项
   * 暂不支持一个列头对应多个数据列的场景。