Show list of all available tasks

* **URL**

  `/tasks`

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
   [
       {
           "id": 1,
           "title": "Example Pending",
           "body": "Body example",
           "status": "Pending"
       },
       {
           "id": 2,
           "title": "Example Done",
           "body": "Body example",
           "status": "Done"
       }
   ]
   ```