**Show Movie**
----
  Returns json data about a single movie.

* **URL**

  /movie/:id

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 

```
{
    "cast": "Chris Pratt, Bryce Dallas Howard, Rafe Spall",
    "comment": "no comment",
    "country": "US",
    "created_at": "2018-06-17T05:20:06.595643",
    "director": "J.A. Bayona ",
    "genre": "Action",
    "id": 1,
    "rating": 0,
    "resource_uri": "/api/movie/1/",
    "title": "Jurassic World",
    "year": "2018"
}
```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
`"GET /api/movie/122222/ HTTP/1.1" 404 0`  
    **Content:** `{ Not Found: /api/movie/122222/ }`


* **Sample Call:**

  ```
GET /api/movie/122222/ HTTP/1.1
Host: localhost:8000
Content-Type: application/json
Cache-Control: no-cache
Postman-Token: fa57c344-5a8a-4259-aa2c-cf3ccde414c8

  ```