docker-compose.yml:

```
version: '3'
services:
  web:
    image: brighthive/data-synthesizer
    ports:
      - "8000:8000"
    volumes:
      - .:/app
    environment:
    - DATABASE_URL=sqlite:///db.sqlite3
```