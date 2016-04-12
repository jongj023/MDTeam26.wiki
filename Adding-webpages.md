#How to add webpages to the current project?

Adding a webpages requires 3 steps.

1. Adding the HTML file (and CSS/JS if needed).  
2. Adding the appropriate controller.   
3. Configuring the security.   

##Add the HMTL
Create a new HTML file under /src/main/webapp/WEB-INF/pages. Add the content accordingly. Remember to add the appropriate Thymeleaf text.

##Add Controller
If the feature/webpage has an entirely new responsibility, add a new Controller class. At the top, place an @Controller tag to indicate its function. Next up, add the appropriate Request method. This is done with the following template:  
`@RequestMapping(value = "/login", method = RequestMethod.GET)`  
The value is the URL that the RequestMapping will be associated with.  
The method is optional and indicated what request is being send. In case forms where both GET and POST is used, this is the way to differentiate with the two methods and URLs.  
Following the @RequestMapping is a regular method:  
       `public ModelAndView exampleMethod() {
           return new ModelAndView("login");
       }  `   
The method above returns the login webpage.

##Adding security
Websecurity is added in the WebSecurityConfig in /src/main/java/com/locker/configuration/. In the `configure` method all the webpages and their security is defined. These are defined as:   
`http.authorizeRequests().antMatcher("<url e.g. /login>").access("hasRole('<role>')");`  