# Bugs

### OAuth issue/note
Using Spring Security OAuth, resource server(aka Github's/or something) will reuse existing active user session, to our app, e.g. after signing in with OAuth, then logout, then access protected apis, no explicit authentication is needed, looks like an auto sign in.
Links for information and discussion:
https://github.com/spring-guides/tut-spring-security-and-angular-js/issues/121

https://github.com/spring-projects/spring-security-oauth/issues/140

https://spring.io/guides/tutorials/spring-security-and-angular-js/#_oauth2_logout_angular_js_and_spring_security_part_ix
