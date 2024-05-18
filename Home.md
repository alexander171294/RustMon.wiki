Welcome to the RustMon wiki!

# Instructions

## Introduction

Exists two ways to run this project, building the HTML & JS, or Building with docker, the first version you can host the files in a standard web hosting like hostgator, or something like that.

But you need to understand that this project is splitted in two projects:

1) The frontend, is the UI and you have a set of features limited, this is a project that can run on a webhosting or a vps/dedicated
2) The backend, is a helper service that adds new features like map rendering, ip geolocalization (countries), valve api, etc.

We will start running the frontend, and then we will run the backend.

# TOOLS

## NodeJS

At minimum you need to install nodejs in your pc: https://nodejs.org/en (Is the tool for build this project)

## Docker

If you have a VPS or dedicated server that can run all the features, you need to install docker, is the easiest way to run this project:

[Digital ocean - Ubuntu tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04)

# The dashboard

## Docker

If you have docker installed in your pc and your server, the only steps that you need to do is build the dockerfile of the projects:

Go to your server and run:

`docker run -p 8084:80 alexander171294/rustmon:latest`

Then you can access using http://your-ip:8084

## Building

You can run this project on a shared web hosting building the html files:

Go to rustmon folder and write:

`npm i`

To install dependencies and:

`npm run build`

Now you have the html files to upload by FTP on /rustmon/dist/rustmon folder.

##