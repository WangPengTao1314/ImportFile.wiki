
## SpringMVC项目搭建问题及解决方案
### 问题一:URL在浏览器中访问时POST请求方式抛出错误405？
   解决：浏览器默认请求方式为GET请求方式，接口处设置为POST,所以请求不通过！或在前台页面上请求方式为Ajax请求，设置POST也可！
### 问题二：用MultipartFile实现文件上传时，具体操作步骤为？
    1:导包：
               ` <dependency>
			<groupId>commons-fileupload</groupId>
			<artifactId>commons-fileupload</artifactId>
			<version>1.3.2</version>
		</dependency>
		<dependency>
			<groupId>commons-io</groupId>
			<artifactId>commons-io</artifactId>
			<version>2.4</version>
		</dependency>`
    2:请求必须为POST请求
    3：XMl文件配置文件上传解析器
     `<bean id="multipartResolver"
		class="org.springframework.web.multipart.commons.CommonsMultipartResolver">
		<property name="maxUploadSize">
			<value>#{1024*1024*5}</value>
		</property>
		<property name="defaultEncoding" value="UTF-8"/>
	</bean>`

###  文件下载待续？













