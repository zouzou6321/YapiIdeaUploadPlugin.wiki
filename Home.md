
### 插件安装

1. idea插件市场在线安装，打开idea preferneces->plugins-> ，安装方式如下：

   搜索WxbYapiUpload,安装即可

2. 离线安装，下载jar 需要 打开idea preferneces->plugins-> install plugin from disk,导入jar 包后(install)，重启即可；

![](https://oscimg.oschina.net/oscnet/744b6794c77d1aa727fdd9cee78efe8a459.jpg)

**注：不同版本的idea安装方式稍有不同；**

### 插件配置

下面两种方式，根据自身项目配置选择一种：

  一、**单模块配置**

1. 在src/main/resources下面新建yapi.xml文件，内容如下：

```xml
<project version="4">
    <component name="yapi">
        <option name="projectToken">d22e8a1c3f586f0f423</option>
        <option name="projectId">93</option>
        <option name="yapiUrl">http://yapi.source3g.com</option>
        <option name="projectType">api</option>
        <option name="returnClass">com.source3g.common.Result</option>
        <!--<option name="attachUploadUrl">http://localhost/fileupload</option>-->
    </component>
</project>
```

二、**多模块配置**

```xml
<component name="yapi">
    <option name="moduleList">moduleName1,moduleName2</option>
  </component>

  <component name="moduleName1">
      <option name="moduleName1.Token">yapi 中项目token</option>
      <option name="moduleName1.Id">yapi 中项目id</option>
      <option name="moduleName1.Url">http://127.0.0.1:3000</option>
      <option name="moduleName1.Type">api</option>
      <option name="moduleName1.AttachUploadUrl">http://localhost/fileupload</option>
  </component>
```

三、**参数获得**

* token获取方式： 打开yapi ->具体项目->设置->token 配置

* 项目id获取方式：打开yapi点击项目，查看url 中project 后面的数字为项目id，如下就是72

  http://127.0.0.1:3000/project/72/interface/api

* yapiUrl 获取方式：部署的yapi 地址

* projectType 填写方式： 根据你要上传的接口类型决定，如果为dubbo 接口就填dubbo ，如果是api 接口就填api

* returnClass 返回包装类：使用拦截器的项目，可指定包装类的位置。没有使用拦截器可不填

* attachUploadUrl 填写方式:上传java 类zip 的url,**可不填**,如果要用请实现http://localhost/fileupload 接口 接口请求参数为 file 文件类型

* moduleList 获取方式：模块名称，用 "," 分割 ，不支持父节点和子模块名称一样的情况

四、**上传**

* 如果是dubbo 项目，选中dubbo interface 文件中的一个方法（要**选中方法名称），右击YapiUpload(alt+u 快捷键)**
* 如果是api 项目，选中controller 类中的方法名称或类名（**不选中类名或者方法名当前类所有接口都上传，此操作会覆盖手动修改yapi的内容），右击YapiUpload(alt+u快捷键)**

## 二、支持的注解

重要的事情说三遍：

**良好的java doc 注释能生成更好的文档**

**良好的java doc 注释能生成更好的文档**

**良好的java doc 注释能生成更好的文档**



#### 1:插件如何生成属性备注 ,通过获得字段备注中的注释

```java
/** 
* 年龄
*/
private Integer age;
```

#### 2:插件如何生成接口名称，通过接口上的注释，或者引用上的 注释

```java
   /**
     * 添加或更新课程数据
     *
     * @param courseOpt
     * @return {@link CommonRes}
     */
    @RequestMapping(value = "/test", method = RequestMethod.POST)
    public Course addOrUpdateCourse(@RequestBody CourseParam courseParam){
    
    }
    
    
    /**
     * @description: 添加或更新课程数据  (@Description 也可）
     * @param: [CourseParam]
     * @return: Course
     * @date: 2018/3/15
     */
     @RequestMapping(value = "/test", method = RequestMethod.POST)
     public Course addOrUpdateCourse(@RequestBody CourseParam courseParam){
    
    }

    
     
     @RequestMapping(value = ICourse.ADD_OR_UPDATA_COURSE, method = RequestMethod.POST)
     public Course addOrUpdateCourse(@RequestBody CourseParam courseParam){
    
     }

     public interface  ICourse{
       /**
        * @description: 添加或更新课程数据  (@Description 也可）
        * @param: [CourseParam]
       */
       ADD_OR_UPDATA_COURSE="test";
     }
```

#### 3:[@link](https://my.oschina.net/u/393) 参数定义展示在字段备注中

```java
第一种@link 方式

/** 
* 状态 {@link com.xxx.constant.StatusConstant}
*/
private Integer status;


第二种@link 方式

import com.xxx.constant.StatusConstant;

/** 
* 状态 {@link StatusConstant}
*/
private Integer status;


不支持方式
import com.xxx.constant.*;

/** 
* 状态 {@link StatusConstant}
*/
private Integer status;
```

#### 4:实现自定义分类

通过在方法或类注释中加 @menu 注释实现，优先级 方法>类>package 下面或者上面的@menu,如果没有自定义 默认为tool-tmp,支持多级分类（多级分类只能是crazy 分支的yapi)

```java
package com.project.demo;

/** 
 *@description: 用户控制器
 *@menu 这里填写类分类名称
 */   
@RestController
public class UserController {

    /**
     * @description: 新增用户
     * @param: [User]
     * @menu: 这里填写方法级别分类名称（比如 多级目录/menu/menu1/menu2)
     * @return: Response<UserDTO>
     * @date: 2018/3/15
     */
     @RequestMapping(value = "/addUser", method = RequestMethod.POST)
     public Response<UserDTO> addUser(@RequestBody User user){
    
    }
}
```

#### 5:支持注解

```java
    String RequestMapping="org.springframework.web.bind.annotation.RequestMapping";

    String GetMapping="org.springframework.web.bind.annotation.GetMapping";

    String PostMapping="org.springframework.web.bind.annotation.PostMapping";

    String PutMapping="org.springframework.web.bind.annotation.PutMapping";

    String DeleteMapping="org.springframework.web.bind.annotation.PutMapping.DeleteMapping";

    String PatchMapping="org.springframework.web.bind.annotation.PutMapping.PatchMapping";

    String RequestBody="org.springframework.web.bind.annotation.RequestBody";

    String RequestParam="org.springframework.web.bind.annotation.RequestParam";

    String RequestHeader="org.springframework.web.bind.annotation.RequestHeader";

    String RequestAttribute="org.springframework.web.bind.annotation.RequestAttribute";
   
    String PathVariable="org.springframework.web.bind.annotation.PathVariable";

    String NotNull="javax.validation.constraints.NotNull";
   
    String NotEmpty="javax.validation.constraints.NotEmpty";
```

#### 支持Request Param 注解

生成的 uid 和bid 备注为 用户id(Integer),baby id(Integer) 如果没有备注，则只有(Integer)

```java
   /**
     * 测试RequestHeader desc 规范的多个
     * @param uid 用户id
     * @param bid baby id
     * @param request
     * @param response
     */
    @RequestMapping(value = "/testRequestDesc4")
    public void testRequestDesc4(@RequestHeader(name = "uid")Integer uid, @RequestParam(name = "bid")Integer bid, HttpServletRequest request, HttpServletResponse response){

    }
```

#### 支持@status注解

支持已发布(done),设计中(design),开发中(undone),已提测(testing),已过时(deprecated),暂停开发(stoping),支持中英文 （crazy 分支)，新增接口默认 开发中,更新时如果没有写status情况下默认使用当前状态

```java
   /**
     * 测试RequestHeader desc 规范的多个
     * @param uid 用户id
     * @status 开发中 (或者 undone)
     * @param request
     * @param response
     */
    @RequestMapping(value = "/testRequestDesc4")
    public void testRequestDesc4(@RequestHeader(name = "uid")Integer uid, @RequestParam(name = "bid")Integer bid, HttpServletRequest request, HttpServletResponse response){

    }

```

## 三、idea注释模板

##### 类注释设置

File-->settings-->Editor-->File and Code Templates-->Includes-->File Header,粘贴如下内容即可。

**记得把作者修改称自己**，Apply后新建类和接口都会自动生成注释。

```
/**
  * @Description:    
  * @Copyright:      Copyright (c) 2019  ALL RIGHTS RESERVED.
  * @Company:        成都国盛天丰技术有限责任公司
  * @Author:         程立涛
  * @CreateDate:     ${DATE} ${TIME}
  * @UpdateDate:     ${DATE} ${TIME}
  * @UpdateRemark:   init
  * @Version:         1.0
  * @menu             ${description}
 */

```

##### 方法注释设置


![图片二](https://oscimg.oschina.net/oscnet/c3273c303e064c1425991e9968a5103ab87.jpg)

1. File-->Settings-->Editor-->Live Templates

2. 默认的快捷键

3. 新建分组，名字随意写

4. 新建的模板，输入的*，也可以输入其他习惯的字母

   **因为IDEA生成注释的默认方式是：/*+模板名+快捷键（比如若设置模板名为add快捷键用Tab，则生成方式为**

   **/*add+Tab），如果不采用这样的生成方式IDEA中没有内容的方法将不可用，例如获取方法参数的methodParameters(）、获取方法返回值的methodReturnType().**

5. 模板名，后面会用到。**记住这个模板名**

6. 方法模板内容如下：

   ```
   *
    * @Description:    $description$
    * @Author:         程立涛
    * @UpdateUser:     程立涛 
    * @Param: $param$
    * @Return: $return$
    * @CreateDate:     $date$ $time$
    * @UpdateDate:     $date$ $time$
    * @version:        1.0
    * @status:         done
   */
   
   ```

   

7. 点击修改应用的地方，如下图选中Java：


![图片三](https://oscimg.oschina.net/oscnet/7f0edfe4696bfa0c4d81f4d96674de53d1f.jpg)
   

8. 模板的效果配置，如下图：

![图片四](https://oscimg.oschina.net/oscnet/401b34cb35bf80927098e94267be7fd749d.jpg)

Apply后，在方法上输入：/*+模板名+Tab键。

##### 属性注释设置

属性上输入：/**+Enter键

## 四、适配功能

在YapiIdeaUploadPlugin插件的功能基础上，针对我们项目开发。即能保证使用最新的插件功能，有可以针对我们项目适配。

* YapiIdeaUploadPlugin

     [github地址](https://github.com/diwand/YapiIdeaUploadPlugin)

* 适配功能

1. 将配置文件从idea目录迁移出来，迁移到src/main/resources目录下，主要是考虑是一般会忽略.idea文件夹，忽略的原因是避免不同开发者协作时产生额外的冲突。
2. 未选中类名或者方法名的情况下上传的，默认上传当前文件中的主类，降低操作成本和学习成本。
3. 泛型中包含的类为基础类的时候，直接将泛型字段作为基础类型。
4. 将Java中的类型和Yapi的类型做映射，确保一致性，以便mock数据自动生成。
5. 增加支持枚举属性，枚举数组属性。

* 2019.09.30更新
1. 解决读取yapi.xml注释的问题。
2. 解决生成content-type不准确的问题。
3. yapi上已完成的接口不去更新，为了手动修改的内容不会被覆盖。
## 五、备注
   **如果在使用插件过程中有特殊需求请及时沟通。**
   
   **因为插件读取接口中的注解和注释，故强烈推荐安装 Alibaba Java Coding Guidelines 插件检查代码规范性，好的代码规范才能生成好的api文档。**

