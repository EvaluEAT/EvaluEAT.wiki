## Prerequisites

* Java 8 installed on your computer
* Docker installed on your computer (for windows see [this DockerHub link](https://hub.docker.com/editions/community/docker-ce-desktop-windows).
* Node.js installed on your computer (it is needed only for JHipster)
* JHipster installed on your computer: `npm install -g generator-jhipster`

## Steps

1. Clone this repository
2. Open repository in Git bash
3. Execute command: `./gradlew bootWar -Pdev jibDockerBuild`
4. Execute command: `docker-compose -f src/main/docker/app.yml up -d`
5. Application will be available at http://localhost:8081 (see also http://localhost:8081/v1/app)