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


4. In Spring Security, an Authentication Filter (e.g., UsernamePasswordAuthenticationFilter for form-based login) intercepts the login request.
This filter extracts the credentials (username and password) from the HTTP request and creates an Authentication Object (typically, a UsernamePasswordAuthenticationToken), which holds the credentials but is not yet authenticated.
Passing the Authentication Object to the Authentication Manager:

The filter passes the Authentication Object to the Authentication Manager (usually ProviderManager), which is responsible for delegating the authentication process to an appropriate Authentication Provider.
The Authentication Manager doesn’t authenticate the user itself but selects the right Authentication Provider to handle the request.
Authentication Provider Handles Validation:

The Authentication Provider (e.g., DaoAuthenticationProvider for database-backed authentication) takes the Authentication Object and performs the actual user authentication.
The Authentication Provider works with two key components:
UserDetailsService: Loads the user-specific data. It retrieves user information (such as username, password, roles) from a data source (e.g., database).
PasswordEncoder: Used to hash and compare passwords. It compares the hashed password from the database with the password entered by the user. Spring recommends using a secure hash function (e.g., BCrypt).
Validating Credentials:

The UserDetailsService fetches the user’s details (e.g., username and password) from the data source.
The PasswordEncoder compares the stored hashed password with the entered password.
If the credentials match, the Authentication Provider marks the Authentication Object as authenticated by setting authenticated = true and adding authorities (roles) to it.
Returning Authentication Result to Authentication Manager:

If authentication is successful, the Authentication Provider returns the authenticated Authentication Object back to the Authentication Manager, which in turn passes it back to the original Authentication Filter.
Storing Authentication in Security Context:

The Authentication Filter places the authenticated Authentication Object into the SecurityContext (part of SecurityContextHolder), which is essentially a container that holds the user’s authentication information for the duration of the session.
This makes the user's authentication state available for subsequent requests.
Generating JWT Token (for Stateless Authentication):

If using JWT for stateless authentication, instead of creating a session (as with traditional session-based authentication), the server generates a JWT token after successful authentication.
This JWT is typically signed (using an HMAC or RSA algorithm) and contains the user’s information (such as username, roles) as claims.
The JWT is returned to the client, usually in the HTTP response body or headers (commonly in the Authorization header as Bearer <token>).
Client Stores the JWT:

The client stores the JWT (usually in local storage or cookies) and attaches it to subsequent requests to protected resources.
JWT Token Validation (Subsequent Requests):

For each subsequent request, the client sends the JWT in the Authorization header (Bearer token).
Spring Security has a JWT Authentication Filter (custom filter or a subclass of OncePerRequestFilter) that intercepts the request, extracts the token, and validates it.
If the token is valid, the filter creates an authenticated Authentication Object from the JWT claims and stores it in the SecurityContext.
If the token is invalid (e.g., expired, tampered with), the request is denied.
Accessing Protected Resources:

If the JWT is valid, the user's authentication is restored from the token, and they can access protected resources based on their roles/authorities.
Since the authentication state is held in the JWT, the application is stateless, meaning there is no need to manage sessions on the server side.

###  Authentication Process for Credentials
   1. The user submits their username and password in the login request (usually a POST request to /login).
   2. Authentication Manager Decides the Provider: 
      ->The Authentication Manager selects the appropriate Authentication Provider to handle the request.
      -> Depending on the configuration, the request could be authenticated against a database, an LDAP server, or an OAuth provider, among other 
          possibilities.
   3. Authentication Provider Validates the Credentials:
      -> The Authentication Provider performs the actual authentication. 
       It uses two key components to validate the user’s identity:
      * UserDetailsService: Retrieves the user’s details (like username, password, and roles) from the configured data source (e.g., a database).
      *  PasswordEncoder: Compares the password entered by the user with the stored encoded password, typically using a hashing algorithm (e.g.bcrypt).
      * If the credentials are correct, the Authentication Provider updates the authentication object with more information, like user roles and 
         authorities. If the credentials are incorrect, an exception (e.g., BadCredentialsException) is thrown.
   4. Storing in the Security Context:
      * The Security Context stores the authenticated authentication object. This allows Spring Security to retain the user's authentication details 
       across requests.

![image](https://github.com/user-attachments/assets/46aa7fe9-3605-42bc-952b-b7012eead514)


      

