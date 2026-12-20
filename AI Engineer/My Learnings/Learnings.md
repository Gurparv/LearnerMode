## UV Tool

Link -> https://docs.astral.sh/uv/concepts/projects/init/#creating-projects
Creating a project 
```Terminal 
uv init example-app
```

Link -> https://docs.astral.sh/uv/concepts/projects/dependencies/

To add a dependency:
```Terminal
uv add httpx
```

To remove a dependency:
```Terminal
uv remove https
```

Link -> https://docs.astral.sh/uv/guides/scripts/#running-scripts
If your script has no dependencies, you can execute it with `uv run`:
```Terminal
uv run example.py
```

---

## Python-dotenv library
```Python
from dotenv import load_dotenv

load_dotenv()  # reads variables from a .env file and sets them in os.environ

# Code of your application, which uses environment variables (e.g. from `os.environ` or
# `os.getenv`) as if they came from the actual environment.
```
#### Load configuration without altering the environment

```Python 
from dotenv import dotenv_values

config = dotenv_values(".env")  # config = {"USER": "foo", "EMAIL": "foo@example.org"}
```

---
## Your First Steps for Calling API
- Quickstart  -> https://developers.openai.com/api/docs/quickstart
- Python openAI sdk -> https://github.com/openai/openai-python
- Responses API -> https://developers.openai.com/api/docs/guides/migrate-to-responses
- API Reference for Responses -> https://developers.openai.com/api/reference/resources/responses/methods/create

```Python
import os
from dotenv import load_dotenv, dotenv_values
from openai import OpenAI

load_dotenv(override=True)

config = dotenv_values(".env")
#print(config)

client = OpenAI()

response = client.responses.create(
        model="gpt-5.6-luna",
        input="Say hello in spanish",
        max_output_tokens=20
        )

print(response)
print('----')
print(response.output_text)
```

---

UV Syncing -> https://docs.astral.sh/uv/concepts/projects/sync/

Locking is the process of [resolving](https://docs.astral.sh/uv/concepts/resolution/) your project's dependencies into a [lockfile](https://docs.astral.sh/uv/concepts/projects/layout/#the-lockfile). 
Syncing is the process of installing a subset of packages from the lockfile into the [project environment](https://docs.astral.sh/uv/concepts/projects/layout/#the-project-environment).

