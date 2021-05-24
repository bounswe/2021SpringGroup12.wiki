## 1: [GET] /books/
#### Query Parameters
* name : Put space between words. Some examples:
  * stephen King 👍🏼 
  * Stephen king 👍🏼 
  * stephen king 👍🏼 
  * Stephen King 👍🏼 
  * stephenking 👎🏼 
  * yuval noah harari 👍🏼 

* max_results : This is optional. You may want to limit the number of books you want to get, this comes handy if that's the case.
####  Example Usages: 
  * http://127.0.0.1:5000/books/?name=stephen%20king&max_results=1
  * http://127.0.0.1:5000/books/?name=yuval%20noah%20harari&max_results=5
  * http://127.0.0.1:5000/books/?name=yuval%20noah%20harari
####  Example Return:
  * `{"copyright": "Copyright (c) 2021 The New York Times Company. All Rights Reserved.", "num_results": 2, "results":
[{"book_author": "Yuval Noah Harari", "book_title": "Homo Deus", "byline": "SIDDHARTHA MUKHERJEE", "isbn13":
["9780062464316"], "publication_dt": "2017-03-13", "summary": "In \u201cHomo Deus,\u201d Yuval Noah Harari suggests the
natural end of the scientific revolution might be human obsolescence.", "uri":
"nyt://book/00000000-0000-0000-0000-000000000000", "url":
"http://www.nytimes.com/2017/03/13/books/review/yuval-noah-harari-homo-deus.html", "uuid":
"00000000-0000-0000-0000-000000000000"}, {"book_author": "Yuval Noah Harari", "book_title": "21 Lessons for the 21st
Century", "byline": "BILL GATES", "isbn13": ["9780525512172"], "publication_dt": "2018-09-04", "summary": "In \u201c21
Lessons for the 21st Century,\u201d Yuval Noah Harari\u2019s latest book, the historian takes on everything from
terrorism to inequality.", "uri": "nyt://book/00000000-0000-0000-0000-000000000000", "url":
"https://www.nytimes.com/2018/09/04/books/review/21-lessons-for-the-21st-century-yuval-noah-harari.html", "uuid":
"00000000-0000-0000-0000-000000000000"}], "status": "OK"}`
* `{"copyright": "Copyright (c) 2021 The New York Times Company. All Rights Reserved.", "num_results": 1, "results":
[{"book_author": "Stephen King", "book_title": "11/22/63", "byline": "ERROL MORRIS", "isbn13": ["9780307951434",
"9780606351461", "9781442344280", "9781442344303", "9781442391635", "9781444727326", "9781451627282", "9781451627299",
"9781451627305", "9781451651645", "9781501120602", "9781594135590"], "publication_dt": "2011-11-13", "summary": "Stephen
King\u2019s time traveler tries to undo some painful history.", "uri":
"nyt://book/00000000-0000-0000-0000-000000000000", "url":
"http://www.nytimes.com/2011/11/13/books/review/11-22-63-by-stephen-king-book-review.html", "uuid":
"00000000-0000-0000-0000-000000000000"}], "status": "OK"}`

* more options coming soon.