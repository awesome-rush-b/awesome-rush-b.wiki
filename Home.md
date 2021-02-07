- [Backend DevLog](#backend-devlog)
  - [1/22/2021 - Brickea](#1222021---brickea)
  - [1/26/2021 - jonah](#1262021---jonah)
  - [1/30/2021 - Brickea](#1302021---brickea)
  - [2/3/2021 - Brickea](#232021---brickea)
  - [2/6/2021 - Brickea](#262021---brickea)
- [Frontend DevLog](#frontend-devlog)
  - [2/3/2021 - Brickea](#232021---brickea-1)

# Backend DevLog

## 1/22/2021 - Brickea

1. package related modification
   * Add ```config```: is used for ```@Configuration``` class
   * Add ```util```: is used for common tool class like jwt.
2. test-related modification
   * Add ```SubscriberControllerTest```
3. dependency related modifications
   * Add ```JUnit``` dependency
4. **BUG** 
   * (fixed) ```mapper``` All insert methods need to be changed. **Because the value of PK cannot be retrieved**
   Take ```UserMapper``` as an example:
        ```java
        // Bug code
        @Insert("insert into user(userId, username, password, email) values " +
                "(UUID(), #{username}, #{password}, #{email})")
        void save(User user);
        // Correct code: user @SelectKey to retrieve the PK
        // Reference: 
        // https://mybatis.org/mybatis-3/apidocs/org/apache/ibatis/annotations/SelectKey.html
        // https://www.cnblogs.com/loveLands/articles/10099768.html
        @SelectKey(statement = "SELECT UUID()", keyProperty = "userId", before = true, resultType = String.class)
        @Insert("insert into user(userId, username, password, email) values " +
                "(#{userId}, #{username}, #{password}, #{email})")
        void save(User user);
        ```
      
## 1/26/2021 - jonah

1. Implemented test classes for DAO classes, and user service
2. Minor change has been made for Dao impl and tag Mapper.
3. All test succeed for DAO classes and Service classes 

## 1/30/2021 - Brickea

1. Package related modification
   * Add ```filter```: is used for configure the ```OncePerRequestFilter``` for checking if the request has valid token.
   * Add ```exception```: is used for configuring the customized exception for backend
   * Add ```exceptionHanlder```: is used for configuring the ```CustomizedResponseEntityExceptionHandler```extends from ```ResponseEntityExceptionHandler```. This will help handle the controller exceptions and do the right exception response. 
   * Add ```security``` in ```config```: is used for configuring springboot security.


## 2/3/2021 - Brickea

1. **BUG**
   * (*fixed*) Cross origin error. CORS is shown in the web browser. [Reference: The theory behind the CORS](https://medium.com/@dtkatz/3-ways-to-fix-the-cors-error-and-how-access-control-allow-origin-works-d97d55946d9)
        ```java
        // Bug code
        // Take UserController as an example
        @RestController
        public class UserController {

        // This bug can be easily fixed by add cross origin annotation
        // Correct code
        // @CrossOrigin should be add at the begin of the controller class
        @CrossOrigin
        @RestController
        public class UserController {
        ```
    * (*fixed*) The [preflight ```OPTIONS``` request](https://developer.mozilla.org/en-US/docs/Glossary/Preflight_request) from ajax cannot get the ```ok``` response. This error is because the backend has an ```OncePerRequestFilter``` for checking if the request has the token. However there is no respone logic for ```OPTIONS``` preflight request. So this preflight will not be able to get the ```ok``` response
        ```java
        // Bug code in JwtRequestFilter extends OncePerRequestFilter
        @Override
        protected void doFilterInternal(HttpServletRequest httpServletRequest,
                                        HttpServletResponse httpServletResponse,
                                        FilterChain filterChain) throws ServletException, IOException {
            final String requestTokenHeader = httpServletRequest.getHeader("Authorization");

            // process jwt token
            ...
        }
        // Correct code
        // The main idea here is to add the logic to process OPTIONS request and return the related headers.
        @Override
        protected void doFilterInternal(HttpServletRequest httpServletRequest,
                                        HttpServletResponse httpServletResponse,
                                        FilterChain filterChain) throws ServletException, IOException {
            // process browser pre request
        //        String origin = httpServletRequest.getHeader("Origin");
            if (httpServletRequest.getMethod().equals("OPTIONS")) {
        //            httpServletResponse.setHeader("Access-Control-Allow-Origin", origin);
                httpServletResponse.setHeader("Access-Control-Allow-Origin","*");
                httpServletResponse.setHeader("Access-Control-Allow-Methods", "POST,GET,PUT,OPTIONS,DELETE");
                httpServletResponse.setHeader("Access-Control-Max-Age", "3600");
                httpServletResponse.setHeader("Access-Control-Allow-Headers", "Origin,X-Requested-With,Content-Type,Accept,Authorization,token");
                httpServletResponse.setStatus(HttpStatus.OK.value());
                return;
            }

            final String requestTokenHeader = httpServletRequest.getHeader("Authorization");

            // process jwt token
            ...
        }

        ```
## 2/6/2021 - Brickea

1. Package related modification
   * Add ```swagger``` in ```config```: used for swagger configuration 
2. Swagger Modification
   * Add ```swagger.properties``` for swagger configuration
   * Add ```SwaggerInfo``` class for auto wiring ```swagger.properties```
   * Modify the ```@Api(tags={""})```, add number prefix to sort the api documentation.
3. Controller related modification
   * Add ```ResponseResult``` to encapsulate the response.

# Frontend DevLog

## 2/3/2021 - Brickea

1. **BUG**
   * (fixed) During cicd process, the ```applicationStart.sh``` The line: ```serve -s build -l 80``` didn't start the right folder. So the frontend folder cannot render the newest work.
        ```sh
        # Bug code
        echo "Start frontendCode "
        cd frontendCode
        sudo nohup serve -s build -l 80 >/dev/null 2>&1 &
        # Correct code
        # ```serve -s {folderName}``` the folderName should represent as absolute path to prevent filepath not found error.
        echo "Start frontendCode "
        sudo nohup serve -s /home/ubuntu/frontendCode/build -l 80 >/dev/null 2>&1 &
        ```