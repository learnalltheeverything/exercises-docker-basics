# The following is wrong, tests ask for a golang image (better!)
#FROM ubuntu:latest
FROM golang:latest
WORKDIR /usr/src/app

# Prerequisites (not relevant when using golang image)
#RUN apt-get update && apt-get install -y curl ca-certificates

# Download and extract Go (not relevant when using golang image)
#RUN curl -sL https://go.dev/dl/go1.27.5.linux-amd64.tar.gz -o go.tar.gz
#RUN tar -C /usr/local -xzf go.tar.gz

# Add go to path (not relevant when using golang image)
#ENV PATH="$PATH:/usr/local/go/bin:$(go env GOPATH)/bin"
# Defining the following environment variables at this point makes the backend expect services that are not there.
# Keeping it commented out in case it gets relevant in the next exercise.
#    PORT=8080 \
#    REQUEST_ORIGIN=127.0.0.1 \
#    REDIS_HOST=127.0.0.1 \
#    POSTGRES_HOST=127.0.0.1

# "import" changes to current "shell" instance (did not work, not preserved between docker layers, also not relevant)
# RUN source $HOME/.profile

# Copy in and build project
COPY . .
RUN go build

# Set environment variables (did not work, not preserved between docker layers, also not relevant)
#RUN PORT=8080
#RUN REQUEST_ORIGIN=127.0.0.1
#RUN REDIS_HOST=127.0.0.1

# Start server
EXPOSE 8080
# Following ports should probably not be exported, maybe that is a docker-compose.yml type of thing we will learn before we combine multiple services.
#EXPOSE 6379
#EXPOSE 5432

CMD ["./server"]