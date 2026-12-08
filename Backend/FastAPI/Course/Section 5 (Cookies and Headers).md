### Header
1. A header is key-value pair attached to an HTTP request or response.
2. Headers contain metadata, supplemental information.
3. Headers do not persist; the client has to attach them to every request, and the server has to attach them to every response.

==TODO Cookies and headers pdf==

```Python title="main.py"
from fastapi import FastAPI, Response

app = FastAPI()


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