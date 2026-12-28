FROM ubuntu:latest
WORKDIR /usr/scr/app

# Copy project in
COPY . .

# Prerequisites
# NodeJS is in the ubuntu package repository, and I think npm is its own package there (?)
# RUN apt update && apt install -y nodejs npm
# Yes, but it is the wrong NodeJS version.
RUN apt update && apt install -y curl
RUN curl -sL https://deb.nodesource.com/setup_16.x | bash
RUN apt install -y nodejs

# Install packages and build app
RUN npm install
RUN npm run build

# Install serve and serve app
RUN npm install -g serve
EXPOSE 5001
CMD ["serve", "-s", "-l", "5001", "build"]