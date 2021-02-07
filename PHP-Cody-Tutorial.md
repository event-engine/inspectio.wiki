InspectIO can connect to a coding bot called **Cody**. With its help you can generate working code from an event map. Check out the slide deck [From Event Storming to Working Code](http://slides.com/prooph/event-driven-development) for a quick overview. This tutorial guides you through the first steps. You'll learn the basics and how you can customize code generation to suit your needs.

## Preparation

We've prepared a repository containing some exercises. 

Please make sure you have installed [Docker](https://docs.docker.com/install/ "Install Docker")
and [Docker Compose](https://docs.docker.com/compose/install/ "Install Docker Compose") to execute the exercises.
PHPUnit is used to validate the results.

**It's important to follow each setup step. The exercises require a specific folder structure to function correctly!**

1. Create a new folder (f.e. in your home directory) that will contain the exercises as well as the coding bot.

```bash
mkdir cody-tutorial
cd cody-tutorial
```
2. Clone coding bot and exercises from Github

```bash
git clone https://github.com/event-engine/php-inspectio-cody.git
git clone https://github.com/event-engine/php-iio-cody-tutorial.git
```
3. Install tutorial dependencies

```bash
cd php-iio-cody-tutorial
docker-compose run --rm composer install 
``` 

4. Setup coding bot

```bash
cd ../php-inspectio-cody
cp .env.dist .env # Adjust UID in .env if needed
cp app.env.dist app.env
docker run --rm -it -v $(pwd):/app prooph/composer:7.4 install
./dev.sh
``` 

5. Create cody tutorial board on InspectIO

_You can use the [InspectIO free version](https://event-engine.io/free-inspectio/) for the tutorial (no login required). InspectIO is a modeling tool specifically designed for remote Event Storming. It ships with realtime collaboration features for teams (only available in paid version). The free version is a standalone variant without any backend connection. Your work is stored in local storage and can be exported. It is hosted on Github Pages and has the same code generation capabilities as the SaaS version._