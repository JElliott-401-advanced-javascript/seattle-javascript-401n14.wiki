**router.param(name, callback)**

Name - name would be the parameter of the callback function, options for callback are req (object), res (object), next (indicating middleware)

**Let's talk Middleware**

**4 types:**

Document - (_this_ refers to the document in document middleware) Functions for this middleware are: validate, save, remove, and init(hooks are synchronous)

Model - (_this_ refers to the model) Function for this middleware is: insertMany

Aggregate - STILL trying to understand this one, more reading needed. 

Query - (_this_ refers to the query) Functions for this middleware are: count, deleteMany, deleteOne, find, findOne, findOneAndDelete, findOneAndRemove, findOneAndUpdate, remove, update, updateOne, updateMany