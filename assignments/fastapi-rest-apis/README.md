# 📘 Assignment: Building REST APIs with FastAPI

## 🎯 Objective

Build a REST API for a to-do list using FastAPI. Practice defining routes, validating JSON request bodies with Pydantic, and choosing HTTP status codes that tell clients what happened.

## 📝 Tasks

### 🛠️ Start FastAPI and List To-Dos

#### Description
Install FastAPI with `python -m pip install "fastapi[standard]"`. Create a `main.py` file with a FastAPI app and store your to-dos in memory, so you do not need a database.

#### Requirements
Completed program should:

- Start locally with `fastapi dev main.py`.
- Return `200 OK` and an empty JSON array (`[]`) from `GET /todos` when the app starts.
- Let you try `GET /todos` from the interactive API documentation at `http://127.0.0.1:8000/docs`.

### 🛠️ Create and Retrieve To-Dos

#### Description
Define a Pydantic model for the JSON the client sends. Give each stored to-do a unique integer ID so clients can retrieve it later.

#### Requirements
Completed program should:

- Require a non-empty string `title` and accept an optional boolean `completed` that defaults to `false`.
- Return `201 Created` from `POST /todos` with the stored to-do, including its ID. For example, sending `{"title": "Finish homework"}` could return:

  ```json
  {"id": 1, "title": "Finish homework", "completed": false}
  ```

- Include newly created to-dos in the response from `GET /todos`.
- Return `200 OK` and the matching to-do from `GET /todos/{todo_id}`, or `404 Not Found` if the ID does not exist.
- Return `422 Unprocessable Entity` when a create request omits the title or sends an empty title.

### 🛠️ Update and Delete To-Dos

#### Description
Add routes to replace and remove stored to-dos. Use the interactive API docs to try a full cycle: create a to-do, mark it complete, delete it, and try to retrieve it again.

#### Requirements
Completed program should:

- Accept the same request model in `PUT /todos/{todo_id}` as in `POST /todos`. Replace the to-do's fields without changing its ID, and return `200 OK` with the updated to-do.
- Remove the to-do with `DELETE /todos/{todo_id}` and return `204 No Content` with no response body.
- Return `404 Not Found` when a client tries to update or delete an ID that does not exist.
- Reflect updates and deletions in `GET /todos`; retrieving a deleted to-do by ID should return `404 Not Found`.
