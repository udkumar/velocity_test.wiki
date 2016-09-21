Please check below URL for expose API

# Exercise 02

> I have created all listed API, you can check as below. I have deploy over Heroku for testing.
> If you have any issue reach to [uday kumar](http://udkumar.github.io/)

1. /:owner_name/articles

>> GET /uday/articles

> https://velocity-test.herokuapp.com/uday/articles

> {"owner_name":"uday","articles":[{"id":1,"name":"iPhone 12SC Plus- 1","price":11.0,"description":"test description for all article- 1","user_name":"uday","created_at":"2016-09-21T18:33:31.000Z","updated_at":"2016-09-21T18:33:31.000Z"},{"id":2,"name":"iPhone 12SC Plus- 2","price":12.0,"description":"test description for all article- 2","user_name":"uday","created_at":"2016-09-21T18:33:31.000Z","updated_at":"2016-09-21T18:33:31.000Z"},.......,{"id":10,"name":"iPhone 12SC Plus- 10","price":20.0,"description":"test description for all article- 10","user_name":"uday","created_at":"2016-09-21T18:33:32.000Z","updated_at":"2016-09-21T18:33:32.000Z"}]}

2. /:articles/:id

>> GET /articles/:id

> https://velocity-test.herokuapp.com/articles/1

> {"owner_name":"uday","id":1,"name":"iPhone 12SC Plus- 1","price":11.0,"description":"test description for all article- 1"}

3. /owners 

>> GET /owners

> https://velocity-test.herokuapp.com/owners

> {"owners":[{"name":"uday kumar"}]}

4. /:owner_name

>> GET /uday

> https://velocity-test.herokuapp.com/uday

> {"owner_name":"uday kumar"}