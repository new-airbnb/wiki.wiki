# Debug Frontend

## Background

Because the environment for developing the frontend module is normally different than that for deploying, and that the backend module is in a different repo and deployed to a standalone Heroku container, the domain names for the backend and frontend module are different, which leads to the cross domain problem.

## Why It's Important

Due to the limit introduced by browsers, javascript in web pages cannot access the cookie sent from the different domain for the backend module, while cookie is essential for authorization.

## Solution

We deployed an Nginx instance on a server, which passes all urls starting with `/api` to the Heroku container our backend module is residing on. Meanwhile, the prefix `/api` is stripped, so the backend could receive the expected request.

For example, if the frontend wish to make a request to `/user/login`, instead of requesting `/user/login`, the frontend should use `/api/user/login`, i.e. add the prefix `/api` to all requests.

We also uploads all frontend files to the server using sftp, so they can be accessed by this Nginx. In the end, the browser should visit the address of this Nginx server.

Consequently, from the view of broswers, all frontend files and backend requests are all in the same domain, thus cross domain problem no longer exists.