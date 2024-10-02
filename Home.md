👍 At its core, Spring Security is really just a bunch of servlet filters that help you add authentication and authorization to your web application.
1. Authentication-> Authentication means your application needs to verify the user's identity, typically done through a username and password check to ensure they are who they claim to be.
2. Authorization-> Authorization defines the permissions and access levels for that user within the application. 

3.  Filter -> Whenever a request arrives at the application, it is first intercepted by a chain of filters called Filter Chain. Other than the 
              filters provided by Spring Security, we can add our custom filters. The FilterChain after authentication, forwards the request to the 
                DisptacherServlet. 
     
### **Analyzing Spring’s FilterChain**
(a) BasicAuthenticationFilter: Tries to find a Basic Auth HTTP Header on the request and if found, tries to authenticate the user with the header’s 
                                username and password.

(b) UsernamePasswordAuthenticationFilter: Tries to find a username/password request parameter/POST body and if found, tries to authenticate the user with those values.

(c) DefaultLoginPageGeneratingFilter: Generates a login page for you, if you don’t explicitly disable that feature. This filter is why you get a default 
                                       login page when enabling Spring Security.

(d) DefaultLogoutPageGeneratingFilter: Generates a logout page for you, if you don’t explicitly disable that feature.

(e) FilterSecurityInterceptor: Does your authorization.

3.1. ### OncePerRequestFilter-> OncePerRequestFilter is a Spring filter that ensures a specific filter is executed only once for a single request, even if the request is f orwarded to multiple servlets. This is particularly useful in scenarios like Spring Security, where actions such as authentication should only occur once per request. By extending OncePerRequestFilter, developers can avoid redundant processing and enhance application efficiency, ensuring that critical operations are performed without repetition. 
This ensures that even if the request is forwarded or dispatched multiple times (within the same request thread), the filter will only be executed once.

###  Implementing OncePerRequestFilter
Let’s look at a detailed implementation of a custom filter using OncePerRequestFilter. This filter validates a JWT token in a Spring Security-based application.
* doFilterInternal(): This method contains the core logic for validating a JWT token. It checks if the token is valid and sets the authentication in the 
   SecurityContextHolder.
* JWT Extraction: The token is extracted from the Authorization header of the request.
* Authentication: If the token is valid, a UsernamePasswordAuthenticationToken is created and stored in the SecurityContext which holds security-related information for the current session.
![image](https://github.com/user-attachments/assets/22071146-108c-449c-aaff-5e964c2de7d4)


###  Authentication Object Creation - When the request is intercepted by the appropriate AuthenticationFilter it retrieves the username and password from the request and creates the Authentication Object. If the extracted credentials are username and password, then UsernamePasswordAuthenticationToken is created.



