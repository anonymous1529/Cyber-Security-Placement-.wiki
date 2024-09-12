# Docker 
Download the Docker https://docs.docker.com/desktop/install/windows-install/
sign in by using google account.
# Postman 
Download the Postman https://www.postman.com/downloads/
# VSC Code ( Go language )

Step 1 : Open the vsc code 
paste this code package main

import (
	"fmt"
	"log"
	"net/http"
)

func main() {
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		switch r.URL.Path {
		case "/hello":
			fmt.Fprintf(w, "Hello, World!")
		case "/name":
			fmt.Fprintf(w, "Roshan")
		case "/RegNumber":
			fmt.Fprintf(w, "28")
		case "/Department":
			fmt.Fprintf(w, "Cyber security")
		case "/Color":
			fmt.Fprintf(w, "Black")
		default:
			http.NotFound(w, r)
		}
	})

	fmt.Printf("Server running (port=8080), route: http://localhost:8080/hello\n")
	if err := http.ListenAndServe(":8080", nil); err != nil {
		log.Fatal(err)
	}
}

step 2 : create docker file and paste the code.
# Use the official Golang image to create a build artifact
FROM golang:1.20 AS builder

# Set the Current Working Directory inside the container
WORKDIR /app

# Copy the entire source code into the container
COPY . .

# Build the Go app
RUN go build -o main .

# Start a new stage with a smaller image
FROM alpine:latest

# Copy the binary file from the builder stage
COPY --from=builder /app/main /app/main

# Expose the necessary port
EXPOSE 8080

# Run the binary file
CMD ["/app/main"]
