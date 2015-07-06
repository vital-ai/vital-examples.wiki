#Vert.x Modules

### Modules List

We created a few sample vert.x modules that can be installed in a vert.x environment.

1. Amazon Echo Humor App [Amazon Echo Humor App](https://github.com/vital-ai/vital-examples/tree/master/amazon-echo-humor-app)
1. Enron JavaScript App [Enron JS App](https://github.com/vital-ai/vital-examples/tree/master/enron-js-app)
1. Movie Recommendations JavaScript App [Movie Recommendations JS App](https://github.com/vital-ai/vital-examples/tree/master/movie-recommendations-js-app)

### Common requirements

* VDK software

All sample modules require the following vert.x modules
* vital-ai~vitalservice-vertx-mod~0.2.253 (Vital AI) [vitalservice-vertx-mod](https://github.com/vital-ai/vital-vertx/tree/rel-0.2.250/vitalservice-vertx-mod)
* io.vertx~mod-web-server~2.0.0-final (Vert.x) [mod-web-server](https://github.com/vert-x/mod-web-server)

Enron and Movie Recommendations JS App also require Vital AI Javascript library
* Vital AI JavaScript library [vital-js](https://github.com/vital-ai/vital-js/tree/rel-0.2.250)

### Deploying all sample modules in a single vert.x instance

We also created a simple [vert.x launcher module/application](https://github.com/vital-ai/vital-vertx/tree/rel-0.2.250/vital-vertx-launcher) that simplifies managing and running vert.x modules
Vital-vertx-launcher is part of vital-vertx product.

1. Install vital-vertx product. VDK installer installs the vital-vertx in $VITAL_HOME/vital-vertx directory but it is not a requirement. vital-vertx location will be referenced as **&lt;vital.vertx.home&gt;**. Build and install vitaservice-vertx-mod and vital-vertx-launcher:

        &lt;vital.vertx.home&gt;/vitalservice-vertx-mod/$ mvn clean package install
        &lt;vital.vertx.home&gt;/vital-vertx-launcher/$ mvn clean package

1. Download [vitalhome-sample](https://github.com/vital-ai/vitalhome-sample) project containing domain ontologies with pre-built groove jars and json schemas (referenced as **&lt;vital.home.sample&gt;**). Copy domain groovy jars into $VITAL_HOME

        ~$ git clone https://github.com/vital-ai/vitalhome-sample.git
        ~$ cp <vital.home.sample>/domain-groovy-jar/* $VITAL_HOME/domain-groovy-jar/

1. Download [vital-examples](https://github.com/vital-ai/vital-examples) project and build the sample projects. vital-examples location will be referenced as **&lt;vital.examples.home&gt;**.

        ~$ git clone https://github.com/vital-ai/vital-examples.git
        <vital.examples.home>/amazon-echo-humor-app& mvn -f install-jars-pom.xml validate
        <vital.examples.home>/amazon-echo-humor-app& mvn clean package
        <vital.examples.home>/enron-js-app$ mvn -f install-jars-pom.xml validate
        <vital.examples.home>/enron-js-app$ mvn clean package
        <vital.examples.home>/movie-recommendations-js-app$ mvn -f install-jars-pom.xml validate
        <vital.examples.home>/movie-recommendations-js-app$ mvn clean package

1. Copy all modules descriptors to vital-vertx-launcher/mods

        ~$ cp -r <vital.vertx.home>/vitalservice-vertx-mod/mods/vital-ai~vitalservice-vertx-mod~0.2.253 <vital.vertx.home>/vital-vertx-launcher/mods/
        ~$ cp -r <vital.examples.home>/amazon-echo-humor-app/mods/vital-examples~amazon-echo-humor-app~0.0.1 <vital.vertx.home>/vital-vertx-launcher/mods/
        ~$ cp -r <vital.examples.home>/enron-js-app/mods/vital-examples~enron-js-app~0.0.1 <vital.vertx.home>/vital-vertx-launcher/mods/
        ~$ cp -r <vital.examples.home>/movie-recommendations-js-app/mods/vital-examples~movie-recommendations-js-app~0.0.1  <vital.vertx.home>/vital-vertx-launcher/mods/

1. Download vital-js - **&lt;vital.js.home&gt;**

        ~$ git clone https://github.com/vital-ai/vital-js.git

1. Set up vitalservice js distribution in enron and movie recommendations js apps
     
        ~$ mkdir <vital.examples.home>/enron-js-app/web/vitalservice
        ~$ cp <vital.js.home>/*  <vital.examples.home>/enron-js-app/web/vitalservice
        ~$ cp <vital.home.sample>/domain-json-schema/enron-dataset-1.0.0.js  <vital.examples.home>/enron-js-app/web/vitalservice
        ~$ mkdir <vital.examples.home>/movie-recommendations-js-app/web/vitalservice
        ~$ cp <vital.js.home>/*  <vital.examples.home>/movie-recommendations-js-app/web/vitalservice
        ~$ cp <vital.home.sample>/domain-json-schema/movielens-1.0.0.js  <vital.examples.home>/movie-recommendations-js-app/web/vitalservice

1. Create a vital-vertx-launcher launch script
 
        <vital.vertx.home>/vital-vertx-launcher$ cp  bin/vitalvertxlauncher.template  bin/vitalvertxlauncher
        <vital.vertx.home>/vital-vertx-launcher$ chmod a+x bin/vitalvertxlauncher

1. Edit &lt;vital.vertx.home&gt;/vital-vertx-launcher/bin/vitalvertxlauncher script and add all modules locations

        List modules = [

          homeDir,

          '<vital.vertx.home>/vitalservice-vertx-mod',

          '<vital.examples.home>/amazon-echo-humor-app',

          '<vital.examples.home>/enron-js-app',

          '<vital.examples.home>/movie-recommendations-js-app'

        ]

1. Customize mod-server to allow amazon-echo webservice endpoint listener, create or edit file: &lt;vital.vertx.home&gt;/vital-vertx-launcher/mods/io.vertx~mod-web-server~2.0.0-final/mod.json

        {

          "main": "**ai.vital.amazon.echo.humor.app.webservice.FunnyBotWebserver**",
          "preserve-cwd": true,
          "description":"Simple web server module for Vert.x",
          "licenses": ["The Apache Software License Version 2.0"],
          "author": "purplefox",
          "keywords": ["webserver", "web", "serve", "html", "http", "web-server", "sockjs", "bridge", "sockjs-bridge", "js"],
          "homepage": "https://github.com/vert-x/mod-web-server"
        }

1. Create shared webroot directory and link apps static directories

        <vital.vertx.home>/vital-vertx-launcher$ mkdir web
        <vital.vertx.home>/vital-vertx-launcher/web$ ln -s <vital.examples.home>/enron-js-app/web  enron-js-app
        <vital.vertx.home>/vital-vertx-launcher/web$ ln -s <vital.examples.home>/movie-recommendations-js-app/web  movie-recommendations-js-app

1. Create common vertx launcher config file (&lt;vital.vertx.home&gt;/vital-vertx-launcher/app.config)

        "vital-ai~vitalservice-vertx-mod~0.2.253"  {
          enabled: true
          instances: 1
          profile: vitaldevelopmentprime
        }
    
        "vital-examples~enron-js-app~0.0.1" {
          dependencies: ["vital-ai~vitalservice-vertx-mod~0.2.253"]
          enabled: true
          instances: 1
        }
        
        "vital-examples~movie-recommendations-js-app~0.0.1" {
          dependencies: ["vital-ai~vitalservice-vertx-mod~0.2.253"]
          enabled: true
          instances: 1
        }
        "io.vertx~mod-web-server~2.0.0-final" {
    
          #do not let the webserver/websocket start before vitalservice is ready
          dependencies: ["vital-ai~vitalservice-vertx-mod~0.2.253"]
          enabled: true
          instances: 1
          web_root: "<vital.vertx.home>/vital-vertx-launcher/web"
          host: 0.0.0.0
          port: 443
          ssl: true
          key_store_path: "__key_store_path__"
          key_store_password: "__key_store_password__"
          route_matcher: true
          static_files: true
          bridge: true
          inbound_permitted: [{address: "vitalservice"}],
          outbound_permitted: [{}]
        }

1. Launch the app

        <vital.vertx.home>/vital-vertx-launcher$ nohup bin/vitalvertxlauncher -c app.config &
