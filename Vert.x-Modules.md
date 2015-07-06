#Vert.x Modules

### Modules List

We created a few sample vert.x modules that can be installed in a vert.x environment.

1. Amazon Echo Humor App [Amazon Echo Humor App](https://github.com/vital-ai/vital-examples/tree/master/amazon-echo-humor-app)
1. Enron JavaScript App [Enron JS App](https://github.com/vital-ai/vital-examples/tree/master/enron-js-app)
1. Movie Recommendations JavaScript App [Movie Recommendations JS App](https://github.com/vital-ai/vital-examples/tree/master/movie-recommendations-js-app)

### Common requirements

* VDK software

All sample modules require the following vert.x modules
* vital-ai~vitalservice-vertx-mod~0.2.252 (Vital AI) [vitalservice-vertx-mod](https://github.com/vital-ai/vital-vertx/tree/rel-0.2.250/vitalservice-vertx-mod)
* io.vertx~mod-web-server~2.0.0-final (Vert.x) [mod-web-server](https://github.com/vert-x/mod-web-server)

Enron and Movie Recommendations JS App also require Vital AI Javascript library
* Vital AI JavaScript library [vital-js](https://github.com/vital-ai/vital-js/tree/rel-0.2.250)

### Deploying all sample modules in a single vert.x instance

We also created a simple [vert.x launcher module/application](https://github.com/vital-ai/vital-vertx/tree/rel-0.2.250/vital-vertx-launcher) that simplifies managing and running vert.x modules
Vital-vertx-launcher is part of vital-vertx product.

1. Install vital-vertx product. VDK installer installs the vital-vertx in $VITAL_HOME/vital-vertx directory but it is not a requirement. vital-vertx location will be referenced as **&lt;vital.vertx.home&gt;**. Build and install vitaservice-vertx-mod and vital-vertx-launcher:

      &lt;vital.vertx.home&gt;/vitalservice-vertx-mod/$ mvn clean package install
      &lt;vital.vertx.home&gt;/vital-vertx-launcher/$ mvn clean package

1. Download [vital-examples](https://github.com/vital-ai/vital-examples) project and build the sample projects. vital-examples location will be referenced as **&lt;vital.examples.home&gt;**.

      ~$ git clone https://github.com/vital-ai/vital-examples.git

      &lt;vital.examples.home&gt;/amazon-echo-humor-app& mvn clean package

      &lt;vital.examples.home&gt;/enron-js-app$ mvn clean package

      &lt;vital.examples.home&gt;/movie-recommendations-js-app$ mvn clean package

1. Download [vitalhome-sample](https://github.com/vital-ai/vitalhome-sample) project containing domain ontologies with pre-built groove jars and json schemas (referenced as **lt;vital.home.sample&gt;**). Copy domain groovy jars into $VITAL_HOME

      ~$ git clone https://github.com/vital-ai/vitalhome-sample.git

      ~$ cp &lt;vital.home.sample&gt;/domain-groovy-jar/* $VITAL_HOME/domain-groovy-jar/

1. Copy all modules descriptors to vital-vertx-launcher/mods

      ~$ cp -r &lt;vital.vertx.home&gt;/vitalservice-vertx-mod/mods/vital-ai~vitalservice-vertx-mod~0.2.252 &lt;vital.vertx.home&gt;/vital-vertx-launcher/mods/

      ~$ cp -r &lt;vital.examples.home&gt;/amazon-echo-humor-app/mods/vital-examples~amazon-echo-humor-app~0.0.1 &lt;vital.vertx.home&gt;/vital-vertx-launcher/mods/

      ~$ cp -r &lt;vital.examples.home&gt;/enron-js-app/mods/vital-examples~enron-js-app~0.0.1 &lt;vital.vertx.home&gt;/vital-vertx-launcher/mods/

      ~$ cp -r &lt;vital.examples.home&gt;/movie-recommendations-js-app/mods/vital-examples~movie-recommendations-js-app~0.0.1 &lt;vital.vertx.home&gt;/vital-vertx-launcher/mods/
 





