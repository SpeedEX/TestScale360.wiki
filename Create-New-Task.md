Create new task

* **URL**

   `/tasks`

* **Method:**
  
  `POST`
  
*  **URL Parameters**

   Not Required

* **Body Parameters**

   |Field|Data Type|Description|
   |---|---|---|
   |title|String|title of task|
   |body|String|detail of tasks|
   |status|Enum|status of task. accepted value are 'Pending' or 'Done'|
   
   *Example*
   ```json
   {
       "title": "New Title",
       "body": "New Body example",
       "status": "Pending"
   }
   ```

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
   ```json
   {
       "id" : 3,
       "title": "New Title",
       "body": "New Body example",
       "status": "Pending"
   }
   ```
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** 
   ```json
   {
       "errorCode": 400,
       "errorMessage": "Cannot deserialize {\"title\":\"title 3\",\"bod\":\"New todo 3\",\"status\":\"Pending\"} to Task object"
   }
   ```

  
   * **Code:** 400 BAD REQUEST <br />
    **Content:**
   ```json
   {
       "errorCode": 400,
       "errorMessage": "Body required"
   }
   ```
