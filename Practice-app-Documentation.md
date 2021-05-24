## 1: [GET] /books/
* name : Put space between words. Some examples:
  * stephen King 👍🏼 
  * Stephen king 👍🏼 
  * stephen king 👍🏼 
  * Stephen King 👍🏼 
  * stephenking 👎🏼 
  * yuval noah harari 👍🏼 

* max_results : This is optional. You may want to limit the number of books you want to get, this comes handy if that's the case.
* example usages: 
  * http://127.0.0.1:5000/books/?name=stephen%20king&max_results=10
  * http://127.0.0.1:5000/books/?name=yuval%20noah%20harari&max_results=3
  * http://127.0.0.1:5000/books/?name=yuval%20noah%20harari
* more options coming soon.