# Phase 2: RESTful API

## Routes (notesRouter.js)

| Method | Path    | Controller     |
| ------ | ------- | -------------- |
| GET    | `/`     | getNotes       |
| GET    | `/:id`  | getNoteById    |
| POST   | `/`     | createNote     |
| PUT    | `/:id`  | updateNote     |
| DELETE | `/:id`  | deleteNote     |

## Controllers (notesController.js)

Each controller:
- Uses `async/await`  
- Wraps logic in `try/catch`  
- Returns JSON with status codes  

### Example: getNotes

```js
export const getNotes = async (req, res) => {
  try {
    const notes = await Note.find();
    return res.status(200).json(notes);
  } catch (error) {
    return res.status(500).json({
      error: 'Internal Server Error',
      message: 'Unexpected error fetching notes.'
    });
  }
};