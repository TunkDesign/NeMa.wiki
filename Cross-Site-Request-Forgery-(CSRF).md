Included with every submission within NeManager is a CSRF token. This is a token to validate that you are you, and not someone trying to be you by stealing your session data.

You are getting the following error `"The CSRF protection failed to validate your token."` because you;
* have more than one tab/window open
* are logged in on multiple browsers/computers at the same time

This shouldn't affect how NeManager works at all, just reload the page you're trying to perform the action on, and it should work again. This is to prevent unauthorized access to your account and data.

> Cross-Site Request Forgery (CSRF) is a type of attack that occurs when a malicious web site, email, blog, instant message, or program causes a user's web browser to perform an unwanted action on a trusted site for which the user is currently authenticated.

_You can read more about Cross-Site Request Forgery **[here](https://www.owasp.org/index.php/Cross-Site_Request_Forgery_(CSRF)_Prevention_Cheat_Sheet)**_