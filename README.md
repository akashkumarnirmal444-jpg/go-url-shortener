# Go URL Shortener

A simple URL Shortener project built using Go (Golang).

## About
This application converts long URLs into short IDs and redirects users to their original URLs.

## Technologies Used
- Go (Golang)
- net/http
- encoding/json
- crypto/md5
- encoding/hex

## Features
- Generate short URLs.
- Store original URLs in memory.
- Retrieve URLs using short IDs.
- Redirect users to original URLs.
- JSON API responses.

## API Endpoints

### GET /
Returns a welcome message.

### POST /shorten
Creates a short URL.

Request:
```json
{
  "url": "https://www.google.com"
}
```

Response:
```json
{
  "short_url": "generated_id"
}
```

### GET /redirect/{id}
Redirects to the original URL.

## How to Run

Clone the repository:

```bash
git clone https://github.com/akashkumarnirmal444-jpg/go-url-shortener.git
```

Go into the project:

```bash
cd go-url-shortener
```

Run:

```bash
go run main.go
```

Server runs at:

```text
http://localhost:3000
```

## Project Structure

```text
go-url-shortener/
├── main.go
├── go.mod
└── README.md
```

## Future Improvements
- Database integration
- URL validation
- Better error handling
- Unit testing

## Author
Akash Kumar Nirmal

GitHub: https://github.com/akashkumarnirmal444-jpg
