👍 At its core, Spring Security is really just a bunch of servlet filters that help you add authentication and authorization to your web application.
1. ## Authentication-> Authentication means your application needs to verify the user's identity, typically done through a username and password check to ensure they are who they claim to be.
2. ## Authorization-> Authorization defines the permissions and access levels for that user within the application. 

3. ## Filter ->Whenever a request arrives at the application, it is first intercepted by a chain of filters called Filter Chain. Other than the filters 
               provided by Spring Security, we can add our custom filters. The FilterChain after authentication, forwards the request to the 
                DisptacherServlet. 
     
### **Analyzing Spring’s FilterChain**
(a) BasicAuthenticationFilter: Tries to find a Basic Auth HTTP Header on the request and if found, tries to authenticate the user with the header’s 
                                username and password.

(b) UsernamePasswordAuthenticationFilter: Tries to find a username/password request parameter/POST body and if found, tries to authenticate the user with those values.

(c) DefaultLoginPageGeneratingFilter: Generates a login page for you, if you don’t explicitly disable that feature. This filter is why you get a default 
                                       login page when enabling Spring Security.

(d) DefaultLogoutPageGeneratingFilter: Generates a logout page for you, if you don’t explicitly disable that feature.

(e) FilterSecurityInterceptor: Does your authorization.

3.1. ### OncePerRequestFilter->  OncePerRequestFilter is a special type of filter in Spring that makes sure a filter is only executed once during a single  
                             request.

Normally, a filter can run multiple times if the request is forwarded between different parts of the app. However, when we extend OncePerRequestFilter, Spring ensures the filter runs just once for the whole request, even if it's forwarded multiple times. This is useful for things like security checks, where we only want to process authentication once per request.




