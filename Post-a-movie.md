**Post a Movie**
----
 Posts data about a single movie.

* **URL**

 /api/movie/


* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
   `id=[integer]`
 

* **Success Response:**

  * **Code:** 201 <br />
    **Content:** 

```
HTTP/1.1 201 Created
Date: Thu, 21 Jun 2018 02:42:27 GMT
Server: WSGIServer/0.2 CPython/3.6.5
Content-Type: text/html; charset=utf-8
Location: /api/movie/11/
Vary: Accept
X-Frame-Options: SAMEORIGIN
Content-Length: 0

```
 
 

* **Sample Call:**

```
curl --dump-header - -H "Content-Type: application/json" -X POST --data   '{"title" : "a movie", "genre" : "Horror", "cast" : "someone",   "director" : "GDT", "year" : "3000","country" : "MX", "comment" : "a comment on this movie", "rating" : 5}' http://localhost:8000/api/movie/
```