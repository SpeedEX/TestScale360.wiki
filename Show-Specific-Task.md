Show specific task by task id

* **URL**

  `/tasks/:id`

* **Method:**
  
  `GET`
  

*  **URL Parameters**

   Not required

* **Body Parameters**

   Not required

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
   ```json
   {
       "id": 1,
       "title": "Example Pending",
       "body": "Body example",
       "status": "Pending"
   }
   ```

* **Error Response:**
  
   Response when specified `id` is not exist
  * **Code:** 204 NO CONTENT <br />
    **Content:** No Body Content