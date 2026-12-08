==DataBases PDF==

ORM (Object Relational Mapper) -> is a library that acts as a translation layer between programming language and SQL.

ORM translated Python code into equivalent SQL statements 
Vice versa - the ORM converts database records into Python object representations.

ORM options in Python ecosystem include SQLModel, SQLAlchemy, Tortoise and more.

We'll choose SQL Model for the simple reason that it is developed by same team who developed FastAPI

Official Guide -> https://fastapi.tiangolo.com/tutorial/sql-databases/

#### 1. Define your Database model (table)
It is class whose responsibility would be to interact with the complimentary table in database.
```Python title="models.py"
from sqlmodel import Field, SQLModel

class Candidates(SQLModel, table = True):
    __tablename__: str = "candidates"
 
    id: int | None = Field(default=None, primary_key=True)    
    name: str = Field()
    age: int = Field()
    skill: str = Field()
```

####  2. Create Database Engine
Its an object in python that manages connections to the database. Its called engine because it powers all the database communication behind the scenes.

```python title="database.py"
from sqlmodel import create_engine


sqlite_file_name = "database.db"
sqlite_url = f"sqlite:///{sqlite_file_name}"

engine = create_engine(sqlite_url, connect_args={"check_same_thread": False}, echo= True)

```

Now to this same file we will add code to create database
```Python title="database.py
from sqlmodel import SQLModel, create_engine

import models

sqlite_file_name = "database.db"
sqlite_url = f"sqlite:///{sqlite_file_name}"

engine = create_engine(sqlite_url, connect_args={"check_same_thread": False}, echo= True)


def create_db_and_tables():
    SQLModel.metadata.create_all(engine)
```

### 3. Initialize this at App Startup

```Python title="main.py"
from fastapi import FastAPI, Response
from contextLib import asynccontextmanager

from database import create_db_and_tables


@asynccontextmanager
async def lifespan(app: FastAPI): 
    # Additional operations before the server shuts down
    create_db_and_tables()
    yield
    # Additional operations after the server shuts down

app = FastAPI(lifespan=lifespan)

@app.get('/')
def home():
    return {"message":"HR portal for candidates"}

# Set cookies
@app.get('/preferences')
def set_preferences(response:Response):
    response.set_cookie('theme', 'dark')
    response.set_cookie('language','fr')
    return { "message" : "preferences updated!!"}

```