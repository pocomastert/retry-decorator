# retry-decorator

Python decorator for retrying functions with exponential backoff.

## Usage

```python
from retry_decorator import retry

@retry(max_attempts=3, delay=1.0, backoff=2.0)
def fetch_data():
    # Your code here
    pass
```
