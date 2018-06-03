# SpringSecurity
## 设置自动拦截登陆
.withUser("user") // #1添加用户名和密码
.password("password")
.roles("USER")
.and()
.withUser("admin") // #2设置admin用户的密码
.password("password")
.roles("ADMIN","USER");
.antMatchers("/resources/**"); //#3设置admin用户的登陆路径
protected void configure(HttpSecurity http) throws Exception {
http.authorizeRequests().antMatchers("/signup", "/about").permitAll()//#7设置登陆路径
.antMatchers("/admin/**").hasRole("ADMIN") // #6设置admin用户的登陆路径
.anyRequest().authenticated() // #7设置admin 用户可拥有 所有权限
.and().formLogin() // #8
.loginPage("/login") // #9
.permitAll(); // #5}
