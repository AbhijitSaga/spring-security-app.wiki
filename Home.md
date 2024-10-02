👍 At its core, Spring Security is really just a bunch of servlet filters that help you add authentication and authorization to your web application.
1. Authentication-> Authentication means your application needs to verify the user's identity, typically done through a username and password check to ensure they are who they claim to be.
2. Authorization-> Authorization defines the permissions and access levels for that user within the application. 

3. Filter ->
filter is a component used to intercept and process HTTP requests and responses. Similar to Servlet Filters, Spring Boot filters allow you to perform various operations such as authentication, authorization, logging, request/response manipulation, and more, before a request reaches your controller or after the response is generated.
### **Analyzing Spring’s FilterChain**
(a) BasicAuthenticationFilter: Tries to find a Basic Auth HTTP Header on the request and if found, tries to authenticate the user with the header’s username and password.

(b) UsernamePasswordAuthenticationFilter: Tries to find a username/password request parameter/POST body and if found, tries to authenticate the user with those values.

(c) DefaultLoginPageGeneratingFilter: Generates a login page for you, if you don’t explicitly disable that feature. THIS filter is why you get a default login page when enabling Spring Security.

(d) DefaultLogoutPageGeneratingFilter: Generates a logout page for you, if you don’t explicitly disable that feature.

(e) FilterSecurityInterceptor: Does your authorization.