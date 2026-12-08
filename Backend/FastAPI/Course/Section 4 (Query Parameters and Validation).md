#### Query parameters
1. Query Paramters are key-value pairs at the end of a route.
2. Query Parameters allow the client to hit the same endpoint but customize the request.
3. A common use case is filtering server records based on or more criteria.

#### Query parameter Structure
1. Query parameter begin with a `?` at the end of the route followed by one or more key-value pairs.
2. The syntax is `key=value`
3. Use an ampersand to separate every two pairs
	1. `?key1=value1&key2=value2`

Q. How FastAPI distinguish between query and path parameters>=,
A. FastAPI will look for the path parameter in the route string surrounded by curly braces (`{room_id}`). FastAPI will assume any other function parameters are query parameters.

```Python title="main.py"
from fastapi import FastAPI, status, HTTPException

app = FastAPI()

candidates = [
        {"id":"001","name":"john", "skill":"python"},
        {"id":"002","name":"tom", "skill":"fastapi"},
        ]

@app.get('/', status_code = status.HTTP_200_OK)
def home():
    return {"message":"HR portal for candidates"}

# Query parameter (Optional)
@app.get('/candidates', status_code = status.HTTP_200_OK)
def get_candidates(name:str | None = None):
    if name:
        for i in candidates:
            if i["name"] == name:
                return {"message":"yes"}
        return{"message":"no"}
    return candidates
```

---

##### Query Type 
Go through lecture - > Annotated Type , The Query Type ,Add Query Validations for Price, AfterValidator Function, 