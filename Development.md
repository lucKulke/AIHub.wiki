# Guidelines

## Implementing new Service

To implement a new ai service you typically want to create a new route. So follow the following steps:

1. Create a new file in routes folder (new_service.py) and inside that file create an instance of the APIRouter and use it to create your new route. Here an example:

```python
from fastapi import APIRouter
from schemas.new_service import NewServiceSchema

router = APIRouter(prefix="/new_service", tags=["new_service"])

@router.post("/option")
def generate_response_of_new_service(request: NewServiceSchema):
    pass

```

1. Go to the main.py file and include the router to the app.

```python
from routers import new_service

app.include_router(new_service.router)
```

3. Now create a new_service.py file in the schema folder. Here you can define your request schemas.

```python
from pydantic import BaseModel

class NewServiceSchema(BaseModel):
    text: str
    option: str
```

4. Now it is time to create the ai service functionality.
   Go to the ai_servieces folder and create a new_service.py file. Inside that file create a Class that is named like your new service and define your functionality in it.

```python
class NewService:
    def __init__(self):
        pass

    def func():
        pass
```
