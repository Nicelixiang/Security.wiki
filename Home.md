# SpringSecurity

#### 导入相关依赖：

```
<dependency>
			<groupId>org.thymeleaf.extras</groupId>
			<artifactId>thymeleaf-extras-springsecurity4</artifactId>
		</dependency>
```

### 获取登陆用户名的信息（默认存储在缓存中）

#### 获取方式：

#### 1.从页面上显示当前登陆的用户名

引入相关依赖：

```
<html xmlns:th="http://www.thymeleaf.org"
      xmlns:sec="http://www.thymeleaf.org/thymeleaf-extras-springsecurity4"><!-- Thymeleaf为我们提供的Spring Security的标签支持 -->
<head>
<!-- 获得当前用户的用户名 -->
    <meta content="text/html;charset=UTF-8"/>
    <title sec:authentication="name"></title> 
```

#### 2.在程序中获得当前登陆用户对应的对象：

```
UserDetails userDetails = (UserDetails) SecurityContextHolder.getContext()
    .getAuthentication()
    .getPrincipal();
```

#### 3.获得当前登陆用户所拥有的所有权限：

```
GrantedAuthority[] authorities = userDetails.getAuthorities();
```

#### 4.可从session中获取登陆用户对象！

#### 二：自定义登陆页面

#### 三：注销用户

​		

```
<li>< a href=" " th:href="logout">
		<i	class="fa fa-sign-out"></i> 退出</ a></li>
```



#### 四：获取登陆用户的用户类型

```
<span sec:authentication="principal.authorities">[ROLE_USER,ROLE_ADMIN]</span>
```

------

### 5.1 Spring Security web 安全配置	

​	第一步是创建Spring Security Java配置。该配置会创建一个Servlet过滤器，该过滤器`springSecurityFilterChain`负责应用程序中的所有安全性（保护应用程序URL，验证提交的用户名和密码，重定向到登录表单等）。你可以在下面找到Spring Security Java Configuration的最基本的例子： 

```
import org.springframework.beans.factory.annotation.Autowired;

import org.springframework.context.annotation.*;
import org.springframework.security.config.annotation.authentication.builders.*;
import org.springframework.security.config.annotation.web.configuration.*;

@EnableWebSecurity
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {

	@Bean
	public UserDetailsService userDetailsService() throws Exception {
		InMemoryUserDetailsManager manager = new InMemoryUserDetailsManager();
		manager.createUser(User.withUsername("user").password("password").roles("USER").build());
		return manager;
	}
}
```

以下为功能的摘要： 

- 要求对应用程序中的每个URL进行认证
- 为您生成一个登录表单
- 允许具有Username 的user 和password 的pwd的用户使用基于表单的身份验证进行身份验证
- 允许用户注销
- [CSRF攻击](https://en.wikipedia.org/wiki/Cross-site_request_forgery)预防
- [会话固定](https://en.wikipedia.org/wiki/Session_fixation)保护
- 安全头集成
  - [HTTP Strict Transport Security](https://en.wikipedia.org/wiki/HTTP_Strict_Transport_Security) for secure requests
  - [X-Content-Type-Options](https://msdn.microsoft.com/en-us/library/ie/gg622941(v=vs.85).aspx) integration
  - Cache Control (can be overridden later by your application to allow caching of your static resources)
  - [X-XSS-Protection](https://msdn.microsoft.com/en-us/library/dd565647(v=vs.85).aspx) integration
  - X-Frame-Options integration to help prevent [Clickjacking](https://en.wikipedia.org/wiki/Clickjacking)
- 以下为servlet的api集成方法
  - [HttpServletRequest#getRemoteUser()](http://docs.oracle.com/javaee/6/api/javax/servlet/http/HttpServletRequest.html#getRemoteUser())
  - [HttpServletRequest.html#getUserPrincipal()](http://docs.oracle.com/javaee/6/api/javax/servlet/http/HttpServletRequest.html#getUserPrincipal())
  - [HttpServletRequest.html#isUserInRole(java.lang.String)](http://docs.oracle.com/javaee/6/api/javax/servlet/http/HttpServletRequest.html#isUserInRole(java.lang.String))
  - [HttpServletRequest.html#login(java.lang.String, java.lang.String)](http://docs.oracle.com/javaee/6/api/javax/servlet/http/HttpServletRequest.html#login(java.lang.String,%20java.lang.String))
  - [HttpServletRequest.html#logout()](http://docs.oracle.com/javaee/6/api/javax/servlet/http/HttpServletRequest.html#logout())

### 5.1.1 AbstractSecurityWebApplicationInitializer

下一步是servlet在War中注册，它可以在Servlet 3.0+环境中使用[Spring的WebApplicationInitializer支持的](https://docs.spring.io/spring/docs/3.2.x/spring-framework-reference/html/mvc.html#mvc-container-config) Java配置中完成。Spring Security提供了一个基类`AbstractSecurityWebApplicationInitializer`，可以确保`springSecurityFilterChain`获得注册。我们使用的方式`AbstractSecurityWebApplicationInitializer`取决于我们是否已经使用Spring，或者，如果Spring Security是我们应用程序中唯一的Spring组件。

 

- [第5.1.2节“不存在Spring的AbstractSecurityWebApplicationInitializer”](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/#abstractsecuritywebapplicationinitializer-without-existing-spring) - 如果您尚未使用Spring，请使用这些说明
- [第5.1.3节“使用Spring MVC的AbstractSecurityWebApplicationInitializer”](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/#abstractsecuritywebapplicationinitializer-with-spring-mvc) - 如果您已经使用Spring，请使用这些说明

### 5.1.2 AbstractSecurityWebApplicationInitializer without Existing Spring

如果您不使用Spring或Spring MVC，则需要将其`WebSecurityConfig`传入超类，以确保配置得到提取。你可以在下面找到一个例子： 

```
import org.springframework.security.web.context.*;

public class SecurityWebApplicationInitializer
	extends AbstractSecurityWebApplicationInitializer {

	public SecurityWebApplicationInitializer() {
		super(WebSecurityConfig.class);
	}
}
```

该`SecurityWebApplicationInitializer`会做以下事情：

- 自动为应用程序中的每个URL注册springSecurityFilterChain过滤器
- 添加一个加载[WebSecurityConfig](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/#jc-hello-wsca)的ContextLoaderListener 。

### 5.1.3使用Spring MVC的AbstractSecurityWebApplicationInitializer

如果我们在应用程序的其他地方使用Spring，我们可能已经有了一个`WebApplicationInitializer`加载我们的Spring配置的东西。如果我们使用以前的配置，我们会得到一个错误。相反，我们应该向现有的Spring Security注册`ApplicationContext`。例如，如果我们使用Spring MVC，我们`SecurityWebApplicationInitializer`会看起来如下所示： 

```
import org.springframework.security.web.context.*;

public class SecurityWebApplicationInitializer
	extends AbstractSecurityWebApplicationInitializer {

}
```

这只会为应用程序中的每个URL注册springSecurityFilterChain过滤器。之后，我们将确保`WebSecurityConfig`已加载到我们现有的ApplicationInitializer中。例如，如果我们使用Spring MVC，它将被添加到`getRootConfigClasses()` 

```
public class MvcWebApplicationInitializer extends
		AbstractAnnotationConfigDispatcherServletInitializer {

	@Override
	protected Class<?>[] getRootConfigClasses() {
		return new Class[] { WebSecurityConfig.class };
	}

	// ... other overrides ...
}
```

## 5.2 HttpSecurity

迄今为止，我们的[WebSecurityConfig](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/#jc-hello-wsca)仅包含有关如何验证用户的信息。Spring Security如何知道我们想要验证的所有用户？Spring Security如何知道我们想要支持基于表单的身份验证？原因是`WebSecurityConfigurerAdapter`在`configure(HttpSecurity http)`方法中提供了一个默认配置，如下所示： 

```
protected void configure(HttpSecurity http) throws Exception {
	http
		.authorizeRequests()
			.anyRequest().authenticated()
			.and()
		.formLogin()
			.and()
		.httpBasic();
}
```

上面的默认配置：

- 确保对我们应用程序的任何请求都要求用户进行身份验证
- 允许用户使用基于表单的登录进行身份验证
- 允许用户使用HTTP基本认证进行认证

您会注意到这个配置与XML命名空间配置非常相似：

```
<http> 
	<intercept-url  pattern = “/ **”  access = “authenticated” /> 
	<form-login /> 
	<http-basic /> 
</ http>
```

关闭XML标签，Java配置等同于使用`and()`允许我们继续配置父项的方法来表达。如果你阅读代码，这也是有道理的。我想配置授权请求并配置表单登录并配置HTTP基本认证。

但是，Java配置具有不同的默认URL和参数。在创建自定义登录页面时请记住这一点。结果是我们的URL更加RESTful。另外，我们使用Spring Security来防止[信息泄漏](https://www.owasp.org/index.php/Information_Leak_(information_disclosure))并不那么明显。例如：

## 5.3 Java配置和表单登录

由于我们没有提及任何HTML文件或JSP，因此您可能想知道登录表单从何时被提示登录。由于Spring Security的默认配置没有明确设置登录页面的URL，因此Spring Security会根据启用的功能自动生成一个URL，并使用处理提交的登录的URL的标准值，用户将默认的目标URL登录后发送到等等。

尽管自动生成的登录页面很方便快速启动和运行，但大多数应用程序都希望提供自己的登录页面。为此，我们可以更新我们的配置，如下所示：

```
protected void configure(HttpSecurity http) throws Exception {
	http
		.authorizeRequests()
			.anyRequest().authenticated()
			.and()
		.formLogin()
			.loginPage("/login") 
			.permitAll();        
}
```

| [![1](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/images/callouts/1.png)](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/#CO1-1) | 更新的配置指定登录页面的位置。                               |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [![2](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/images/callouts/2.png)](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/#CO1-2) | 我们必须授予所有用户（即未经身份验证的用户）访问我们的登录页面。该`formLogin().permitAll()`方法允许所有用户访问与基于表单的登录相关的所有URL。 |

下面是一个使用JSP实现的用于当前配置的登录页面示例： 

| ![[注意]](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/images/note.png) |
| ------------------------------------------------------------ |
| 下面的登录页面代表我们当前的配置。如果某些默认设置不能满足我们的需求，我们可以轻松更新我们的配置。 |

```
<c:url value="/login" var="loginUrl"/>
<form action="${loginUrl}" method="post">       
	<c:if test="${param.error != null}">        
		<p>
			Invalid username and password.
		</p>
	</c:if>
	<c:if test="${param.logout != null}">       
		<p>
			You have been logged out.
		</p>
	</c:if>
	<p>
		<label for="username">Username</label>
		<input type="text" id="username" name="username"/>	
	</p>
	<p>
		<label for="password">Password</label>
		<input type="password" id="password" name="password"/>	
	</p>
	<input type="hidden"                        
		name="${_csrf.parameterName}"
		value="${_csrf.token}"/>
	<button type="submit" class="btn">Log in</button>
</form>
```

| [![1](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/images/callouts/1.png)](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/#CO2-1) | 通往`/login`URL 的POST 将尝试对用户进行身份验证              |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [![2](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/images/callouts/2.png)](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/#CO2-2) | 如果查询参数`error`存在，则认证尝试失败                      |
| [![3](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/images/callouts/3.png)](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/#CO2-3) | 如果查询参数`logout`存在，用户已成功注销                     |
| [![4](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/images/callouts/4.png)](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/#CO2-4) | 用户名必须作为名为*username*的HTTP参数存在                   |
| [![五](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/images/callouts/5.png)](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/#CO2-5) | 密码必须作为名为*password*的HTTP参数存在                     |
| [![6](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/images/callouts/6.png)](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/#CO2-6) | 我们必须在[第18.4.3节“包含CSRF令牌”中](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/#csrf-include-csrf-token)了解更多信息，请阅读参考资料的[第18章“ *跨站点请求伪造”（CSRF）*](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/#csrf)部分 |

## 5.4授权请求

我们的示例只需要用户进行身份验证，并已为我们的应用程序中的每个URL完成此操作。我们可以通过向我们的`http.authorizeRequests()`方法添加多个子项来为我们的URL指定自定义需求。例如： 

```
protected void configure(HttpSecurity http) throws Exception {
	http
		.authorizeRequests()                                                                
			.antMatchers("/resources/**", "/signup", "/about").permitAll()                  
			.antMatchers("/admin/**").hasRole("ADMIN")                                      
			.antMatchers("/db/**").access("hasRole('ADMIN') and hasRole('DBA')")            
			.anyRequest().authenticated()                                                   
			.and()
		// ...
		.formLogin();
}
```

| [![1](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/images/callouts/1.png)](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/#CO3-1) | 该`http.authorizeRequests()`方法有多个子类，每个匹配者按照他们声明的顺序考虑。 |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [![2](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/images/callouts/2.png)](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/#CO3-2) | 我们指定了任何用户都可以访问的多个网址格式。具体来说，如果URL以“/ resources /”开头，等于“/ signup”或等于“/ about”，则任何用户都可以访问请求。 |
| [![3](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/images/callouts/3.png)](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/#CO3-3) | 任何以“/ admin /”开头的网址都将限制为具有“ROLE_ADMIN”角色的用户。您会注意到，由于我们正在调用该`hasRole`方法，我们不需要指定“ROLE_”前缀。 |
| [![4](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/images/callouts/4.png)](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/#CO3-4) | 任何以“/ db /”开头的URL都需要用户同时拥有“ROLE_ADMIN”和“ROLE_DBA”。你会注意到，因为我们正在使用`hasRole`表达式，所以我们不需要指定“ROLE_”前缀。 |
| [![五](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/images/callouts/5.png)](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/#CO3-5) | 任何尚未匹配的URL只需要用户进行身份验证                      |

## 5.5处理注销

使用时`WebSecurityConfigurerAdapter`，会自动应用注销功能。默认情况下，访问URL `/logout`将通过以下方式设置登录用户：

- 使HTTP会话无效
- 清理已配置的任何RememberMe认证
- 清除 `SecurityContextHolder`
- 重定向到 `/login?logout`

但是，类似于配置登录功能，您还可以有多种选项来进一步自定义注销要求： 

```
protected void configure(HttpSecurity http) throws Exception {
	http
		.logout()                                                                
			.logoutUrl("/my/logout")                                                 
			.logoutSuccessUrl("/my/index")                                           
			.logoutSuccessHandler(logoutSuccessHandler)                              
			.invalidateHttpSession(true)                                             
			.addLogoutHandler(logoutHandler)                                         
			.deleteCookies(cookieNamesToClear)                                       
			.and()
		...
}
```

| [![1](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/images/callouts/1.png)](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/#CO4-1) | 提供注销支持。这在使用时会自动应用`WebSecurityConfigurerAdapter`。 |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [![2](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/images/callouts/2.png)](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/#CO4-2) | 触发注销的URL（默认为`/logout`）。如果启用CSRF保护（默认），则该请求也必须是POST。有关更多信息，请咨询[JavaDoc](https://docs.spring.io/spring-security/site/docs/current/apidocs/org/springframework/security/config/annotation/web/configurers/LogoutConfigurer.html#logoutUrl-java.lang.String-)。 |
| [![3](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/images/callouts/3.png)](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/#CO4-3) | 注销后重定向到的URL。默认是`/login?logout`。有关更多信息，请咨询[JavaDoc](https://docs.spring.io/spring-security/site/docs/current/apidocs/org/springframework/security/config/annotation/web/configurers/LogoutConfigurer.html#logoutSuccessUrl-java.lang.String-)。 |
| [![4](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/images/callouts/4.png)](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/#CO4-4) | 让我们来指定一个自定义`LogoutSuccessHandler`。如果指定，`logoutSuccessUrl()`则忽略。有关更多信息，请咨询[JavaDoc](https://docs.spring.io/spring-security/site/docs/current/apidocs/org/springframework/security/config/annotation/web/configurers/LogoutConfigurer.html#logoutSuccessHandler-org.springframework.security.web.authentication.logout.LogoutSuccessHandler-)。 |
| [![五](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/images/callouts/5.png)](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/#CO4-5) | 指定`HttpSession`在注销时是否使无效。默认的是true。配置`SecurityContextLogoutHandler`封面。有关更多信息，请咨询[JavaDoc](https://docs.spring.io/spring-security/site/docs/current/apidocs/org/springframework/security/config/annotation/web/configurers/LogoutConfigurer.html#invalidateHttpSession-boolean-)。 |
| [![6](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/images/callouts/6.png)](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/#CO4-6) | 添加一个`LogoutHandler`。`SecurityContextLogoutHandler`被添加为`LogoutHandler`默认的最后一个。 |
| [![7](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/images/callouts/7.png)](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/#CO4-7) | 允许指定要在注销成功时删除的cookie的名称。这是`CookieClearingLogoutHandler`明确添加a的捷径。 |

| ![[注意]](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/images/note.png) |
| ------------------------------------------------------------ |
| 注销当然也可以使用XML名称空间表示法进行配置。有关更多详细信息，请参阅Spring Security XML命名空间部分中有关[注销元素](https://docs.spring.io/spring-security/site/docs/4.2.6.RELEASE/reference/htmlsingle/#nsa-logout)的文档。 |

通常，为了自定义注销功能，您可以添加 `LogoutHandler` 和/或`LogoutSuccessHandler` 实现。对于很多常见的场景，这些处理程序在使用流利API时会在封面下应用。