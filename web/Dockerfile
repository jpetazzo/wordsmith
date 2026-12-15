FROM golang:1.22-alpine AS build
WORKDIR /app
COPY dispatcher.go .
RUN go mod init web && CGO_ENABLED=0 go build -o dispatcher dispatcher.go

FROM scratch
WORKDIR /app
COPY --from=build /app/dispatcher .
COPY static ./static
EXPOSE 80
CMD ["./dispatcher"]