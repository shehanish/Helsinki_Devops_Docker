FROM golang:1.16

EXPOSE 8080

WORKDIR /usr/src/app

# Copy dependency manifests first so Docker caches Go modules
COPY go.mod go.sum ./
RUN go mod download

# Copy the rest of the source code
COPY . .

# Compile the Go application into a binary named "server"
RUN go build

CMD ["./server"]
