FROM golang:1.25.2
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY main.go parcel.go ./
COPY tracker.db ./
RUN go build -o /parcel-app
CMD ["/parcel-app"]