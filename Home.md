# Project Rakan
Project Rakan is a gerrymandering analysis tool. It is capable of doing:

- Downloading state information files from the US Census and Harvard
- Performing stochastic gradient descents to find optimal maps that consider:
  - The Voter's Rights Act Law
  - Population distribution between districts
  - Compactness of districts
  - How well the districts respect existing borders
- Rating maps suggested by users using the same metric through a browser
- Calculating the probability a given map (generated or user submitted) is gerrymandered.
- Creating maps that are unlikely to be gerrymandered.

# Installation Instructions

Rakan is composed of two parts: a backend server Django API server and a frontend node.js server. 

## Frontend Installation Instructions

// todo

## Backend Installation Instructions

The backend is most easily installed using `docker`.

```sh
git clone https://github.com/project-rakan/rakan.git
cd rakan
docker build . -t rakan # builds/installs correct packages
```
Please report any installation issues [here](https://github.com/project-rakan/rakan/issues).

# Running the Project

## Frontend Running Instructions

// todo

## Backend Running Instructions

The following commands will install and run the backend (note backend and frontend both need to be running at the same time). Since we're still in development iterations, the following will launch a development server.

```sh
docker run --rm -it -p "8000:8000" rakan bash -c 'cd /home/project/bladecaller/ && python3.7 manage.py runserver 0.0.0.0:8000'
```
This will launch a development server available at http://localhost:8000.

# Reporting Issues

All issues should be reported using the [github issue tracker](https://github.com/project-rakan/one-deployment/issues/new?assignees=&labels=&template=bug_report.md). Please include the following information:

- Step by step instructions on how to reproduce the bug
- Behavior you expected
- Behavior observed
- Any logs/screenshots available to better explain your problem

# Further Documentation

Please see the respective [backend](https://github.com/project-rakan/rakan/wiki) and [frontend](https://github.com/project-rakan/xayah/wiki) wikis for developer documentation.