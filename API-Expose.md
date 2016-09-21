Please check below URL for expose API

# Exercise 02

> I have created all listed API, you can check as below

1. /:owner_name/articles

>> GET /uday/articles

> {"owner_name":"uday","articles":[{"id":1,"name":"iPhone 12SC Plus- 1","price":11.0,"description":"test description for all article- 1","user_name":"uday","created_at":"2016-09-21T18:33:31.000Z","updated_at":"2016-09-21T18:33:31.000Z"},{"id":2,"name":"iPhone 12SC Plus- 2","price":12.0,"description":"test description for all article- 2","user_name":"uday","created_at":"2016-09-21T18:33:31.000Z","updated_at":"2016-09-21T18:33:31.000Z"},.......,{"id":10,"name":"iPhone 12SC Plus- 10","price":20.0,"description":"test description for all article- 10","user_name":"uday","created_at":"2016-09-21T18:33:32.000Z","updated_at":"2016-09-21T18:33:32.000Z"}]}

2. /:articles/:id

>> GET /articles/:id

> {"owner_name":"uday","id":1,"name":"iPhone 12SC Plus- 1","price":11.0,"description":"test description for all article- 1"}

3. /owners 

>> GET /owners

> {"owners":[{"name":"uday kumar"}]}

4. /:owner_name

>> GET /uday

> {"owner_name":"uday kumar"}