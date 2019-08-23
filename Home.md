Welcome to the api-rate-limiting wiki!


galeksandrp commented Aug 28, 2015 • 
edited 
For requests using Basic Authentication or OAuth, you can make up to 5,000 requests per hour. For unauthenticated requests, the rate limit allows you to make up to 60 requests per hour. Unauthenticated requests are associated with your IP address, and not the user making requests. Note that the Search API has custom rate limit rules.
https://developer.github.com/v3/#rate-limiting
Looks like really problem for users behind NAT, and organizations. I created a webpage that disable GitHub API functionality for sites that use unauthenticated requests on a hour.
 
 @twbs / bootstrap / http://getbootstrap.com/
https://api.github.com/repos/twbs/bootstrap?callback=callback
 
 @twbs / ratchet / http://goratchet.com/
https://api.github.com/repos/twbs/ratchet?callback=callback
 
 @twitter / twitter.github.com / https://twitter.github.io/
https://api.github.com/orgs/twitter/repos?callback=jQuery17109901945712044835_1440780591169&per_page=100&page=1&_=1440780591176
https://api.github.com/orgs/twitter/members?callback=jQuery17109901945712044835_1440780591170&per_page=100&page=1&_=1440780591180
 
 @IBM / ibm.github.io / https://ibm.github.io/
Uses client_id and client_secret.
// These client tokens are for a dummy app, and there is no user specific information that we get, so
// all in all, pretty safe to expose this here.
 
 @Yelp / yelp.github.io / https://yelp.github.io/
https://api.github.com/users/yelp/repos?per_page=100
https://api.github.com/orgs/yelp/members



This was referenced Jun 2, 2016 
Avoid 60 requests per hour limit Yelp/yelp.github.io#15 
Closed 

Avoid 60 requests per hour limit twitter/twitter.github.io#53