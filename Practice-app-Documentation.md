## 1: /books/

<details> <summary> [GET] </summary> 


  * #### Definition:
    * Users can get the information of the books of an author. Information includes review url, publication date, summary, isbn numbers, etc. 
    * [NYTimes API](https://developer.nytimes.com/apis) is used to get data. Then those data stored in our database for further reference.
  * #### Query Parameters
    * name : Put space between words. Some examples:
      * stephen King 👍🏼 
      * Stephen king 👍🏼 
      * stephen king 👍🏼 
      * Stephen King 👍🏼 
      * stephenking 👎🏼 
      * yuval noah harari 👍🏼 
      * victorh ugo 👎🏼 

    * max_results : This is optional. You may want to limit the number of books you want to get, this comes handy if that's the case.
  * ####  Example Usages: 
    * `http://127.0.0.1:5000/books/?name=stephen%20king&max_results=1`
    * `http://127.0.0.1:5000/books/?name=yuval%20noah%20harari&max_results=5`
    * `http://127.0.0.1:5000/books/?name=yuval%20noah%20harari`
    * ```javascript
          var axios = require('axios');
          var config = {
            method: 'get',
            url: 'http://127.0.0.1:5000/books/?name=stephen king',
            headers: { }
          };

          axios(config)
          .then(function (response) {
            console.log(JSON.stringify(response.data));
          })
          .catch(function (error) {
            console.log(error);
          });
       ```
  * ####  Example Return:
    * ```http
      {
        "books": [
            {
                "book_author": "Stephen King",
                "book_title": "11/22/63",
                "isbn13": [
                    "9780307951434",
                    "9780606351461",
                    "9781442344280",
                    "9781442344303",
                    "9781442391635",
                    "9781444727326",
                    "9781451627282",
                    "9781451627299",
                    "9781451627305",
                    "9781451651645",
                    "9781501120602",
                    "9781594135590"
                ],
                "publication_dt": "2011-11-13",
                "summary": "Stephen King’s time traveler tries to undo some painful history.",
                "uri": "nyt://book/00000000-0000-0000-0000-000000000000",
                "url": "http://www.nytimes.com/2011/11/13/books/review/11-22-63-by-stephen-king-book-review.html",
                "uuid": "00000000-0000-0000-0000-000000000000"
            }
        ],
        "num_results": 1
       }
       ```
    *  ```http
       {
        "books": [
            {
                "book_author": "Yuval Noah Harari",
                "book_title": "Homo Deus",
                "isbn13": [
                    "9780062464316"
                ],
                "publication_dt": "2017-03-13",
                "summary": "In “Homo Deus,” Yuval Noah Harari suggests the natural end of the scientific revolution might be human obsolescence.",
                "uri": "nyt://book/00000000-0000-0000-0000-000000000000",
                "url": "http://www.nytimes.com/2017/03/13/books/review/yuval-noah-harari-homo-deus.html",
                "uuid": "00000000-0000-0000-0000-000000000000"
            },
            {
                "book_author": "Yuval Noah Harari",
                "book_title": "21 Lessons for the 21st Century",
                "isbn13": [
                    "9780525512172"
                ],
                "publication_dt": "2018-09-04",
                "summary": "In “21 Lessons for the 21st Century,” Yuval Noah Harari’s latest book, the historian takes on everything from terrorism to inequality.",
                "uri": "nyt://book/00000000-0000-0000-0000-000000000000",
                "url": "https://www.nytimes.com/2018/09/04/books/review/21-lessons-for-the-21st-century-yuval-noah-harari.html",
                "uuid": "00000000-0000-0000-0000-000000000000"
            }
        ],
        "num_results": 2
       }
       ```
* ### Screenshots:
  * ![Screenshot from 2021-06-06 13-44-03](https://user-images.githubusercontent.com/47869761/120922125-1273ac80-c6d0-11eb-8c09-e4bfe053f9a6.png)
  * ![Screenshot from 2021-06-06 13-44-43](https://user-images.githubusercontent.com/47869761/120922127-130c4300-c6d0-11eb-803b-14c1ae468eea.png)
 


</details>

<details> <summary> [POST]  </summary> 

  * #### Definition:
    * Users can post the information of the books. Information includes title, author, review url, publication date, summary, isbn numbers, etc. 
    * Title and author must be supplied! Other fields are optional.

  * #### Request Body
    * book_title:           string,
    * book_author:          string
    * url:                  string
    * publication_dt:       string,
    * summary:              string,
    * uuid:                 string,
    * uri:                  string,
    * isbn13:               list of strings
  * ####  Example Usages: 
    * ```http
        POST /books/ HTTP/1.1
        Host: 127.0.0.1:5000
        Content-Type: application/json
        Content-Length: 127
        {
            "book_title": "50 Soruda Yapay Zeka",
            "book_author": "Cem Say",
            "isbn13": [
                "1234",
                "485"
            ]
        }
      ```
    * ```javascript
        var axios = require('axios');
        var data = JSON.stringify({
          "url": "",
          "publication_dt": "2018-10-13",
          "byline": "",
          "book_title": "50 Soruda Yapay Zeka",
          "book_author": "Cem Say",
          "summary": "",
          "uuid": "00000000-0000-0000-0000-000000000000",
          "uri": "nyt://book/00000000-0000-0000-0000-000000000000",
          "isbn13": [
            "9786055888589"
          ]
        });

        var config = {
          method: 'post',
          url: 'http://127.0.0.1:5000/books/',
          headers: { 
            'Content-Type': 'application/json'
          },
          data : data
        };

        axios(config)
        .then(function (response) {
          console.log(JSON.stringify(response.data));
        })
        .catch(function (error) {
          console.log(error);
        });
      ```
    * ```python
          import requests
          import json

          url = "http://127.0.0.1:5000/books/"

          payload = json.dumps({
            "url": "",
            "publication_dt": "2018-10-13",
            "byline": "",
            "book_title": "50 Soruda Yapay Zeka",
            "book_author": "Cem Say",
            "summary": "",
            "uuid": "00000000-0000-0000-0000-000000000000",
            "uri": "nyt://book/00000000-0000-0000-0000-000000000000",
            "isbn13": [
              "9786055888589"
            ]
          })
          headers = {
            'Content-Type': 'application/json'
          }

          response = requests.request("POST", url, headers=headers, data=payload)

          print(response.text)
      ```
  * ####  Example Return:
    * `Book added succesfully!`
### Screenshots
  * ![Screenshot from 2021-06-06 13-56-34](https://user-images.githubusercontent.com/47869761/120922130-13a4d980-c6d0-11eb-8bf0-db947c1f4383.png)
  * ![Screenshot from 2021-06-06 13-55-04](https://user-images.githubusercontent.com/47869761/120922128-13a4d980-c6d0-11eb-8121-0e7432577a22.png)


</details>


## 2: /convert/
* ### [GET] 
  * #### Definition:
    * Users can get the information of the daily currency exchange rate. Information includes date, currencies, exchange rate, calculated amount of given money.
    * [exchangerate.host API](https://exchangerate.host/#/) is used to get data. Then the data stored in our database for further reference.
  * #### Query Parameters
    * from :  Default is EUR. If you enter a non-existing currency it uses EUR data
      * USD 👍🏼 
      * EUR 👍🏼 
      * TRY 👍🏼 
      * BTC 👍🏼 

    * to: Must be given correctly.
    * amount : This is optional. User may want to calculate the amount of your money in other currency.
  * ####  Example Usages: 
    * http://127.0.0.1:5000/convert/?from=USD&to=TRY&amount=5
    * http://127.0.0.1:5000/convert/?from=USD&to=TRY
    * http://127.0.0.1:5000/convert/?from=EUR&to=USD
  * ####  Example Return:
    * `{
    "date": "2021-05-28",
    "info": {
        "rate": 8.50186
    },
    "query": {
        "amount": 1,
        "from": "USD",
        "to": "TRY"
    },
    "result": 42.5093,
    "success": true
}`
    * `{
    "date": "2021-05-28",
    "info": {
        "rate": 8.50186
    },
    "query": {
        "amount": 1,
        "from": "USD",
        "to": "TRY"
    },
    "result": 8.50186,
    "success": true
}`
    * `{
    "date": "2021-05-28",
    "info": {
        "rate": 1.21882
    },
    "query": {
        "amount": 1,
        "from": "EUR",
        "to": "USD"
    },
    "result": 1.21882,
    "success": true
}`

* ### [POST] 
  * #### Definition:
    * Users can post a exchange rate value for a specific date for two currencies.
    * Date, rate and two currency name must be given.

  * #### Request Body
    * date:           string,
    * from:           string,
    * to:             string,
    * rate:           float

  * ####  Example Usages: 
    *   POST /convert/ HTTP/1.1
Host: 127.0.0.1:5000
Content-Type: application/json
Content-Length: 86

{
    "from": "USD",
    "to":   "TRY",
    "date": "2016-01-09",
    "rate": 3.2
} 

  * ####  Example Return:
    * `You have successfully inserted your data to db`

## 3: /name_information

<details> <summary> [GET] </summary> 


  * #### Definition:
    * Users can get the average age for given name and country fields. The resulting information is the combination of data acquired from agify.io and 
application database.
    * [Agify API](https://agify.io) is used to get data.
  * #### Query Parameters
    * name : String field with UTF-8
    * country : This is optional. 
The data acquired from the agify api is using "ISO 3166-1 alpha-2" protocol for country codes. 
The data acquired from the database is what users saved so it can be anything.
  * ####  Example Usages: 
    * http://127.0.0.1:5000/name_information?name=berk&country=TR
    * http://127.0.0.1:5000/name_information?name=berk&country=turkey (only uses information from database)
    * http://127.0.0.1:5000/name_information?name=berk
  * ####  Example Return:
    * `{
        "name": "berk",
        "age": 32,
        "count": 12339,
        "country": "TR"
    }`
    * `{
        "name": "berk",
        "age": 27,
        "count": 16000
    }`

</details>

<details> <summary> [POST]  </summary> 

  * #### Definition:
    * Users can save new name information to the database to be included later querries. 
    * All fields denoted below are required.

  * #### Request Body
    * name:           string
    * age:            int
    * country:        string
  * ####  Example Body: 
    * `{`
    `"name": "talha",`
    `"age": 23,`
    `"country": "Turkey"`
`}`
  * ####  Example Return:
    * "Your name information has been added to database!", status=200 (Success)
    * "Your information couldnt be saved! Please try again later!", status=403  (Possible DB connection error)
    * "Please provide correct information in body as json", status=400  (Bad Request)

</details>