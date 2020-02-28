## **HTML**
* `GET /` `StaticPagesController#root`

## **API Endpoints**
### **session**
* `POST /api/session` - login
* `DELETE /api/session` - logout

### **movies**
* `GET /api/movies` - returns the relevant `movies` filtered by `data`/`params`

### **people**
* `GET /api/people` - returns the relevant `people` filtered by `data`/`params`

### **tags**
* `GET /api/tags` - returns the relevant `movies`/`people` filtered by `data`/`params`
* `GET /api/tags/:id` - return all `movies`/`people` associated with `tag` `id`

### **users**
* `GET /api/users` - returns the relevant `users` filtered by `data`/`params`
* `POST /api/users` - sign up / create a new user

### **reviews**
* `POST /api/movies/:id/reviews` - create a review
* `DELETE /api/reviews/:id` - remove a review
* `PATCH /api/reviews/:id` - edit a review

### **ratings**
* `POST /api/movies/:id/ratings` - create a rating
* `DELETE /api/ratings/:id` - remove a rating
* `PATCH /api/ratings/:id` - edit a rating




