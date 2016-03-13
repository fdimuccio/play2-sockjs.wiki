Since SockJS uses different uri to support different transports it can not be instantiated as a classic Play action handler, instead it must be used inside a SockJSRouter. Each SockJSRouter can contain only one SockJS handler, however the application can contain as many SockJSRouter as you need.

Choose one of:
* [Scala API](#scala-api)
* [Java API](#java-api)

## Scala API

A SockJS endpoint could be implemented in two ways:
* [by using SockJSRouter builder](#sockjsrouter-builder-facility)
* [by extending SockJSRouter trait](#extending-sockjsrouter-trait)

##### SockJSRouter builder facility:

```scala
package controllers

import play.api.mvc._
import play.api.libs.iteratee._
import play.sockjs.api._

object Application extends Controller {

    def index = Action {
        Ok("It Works!")
    }

    // it must be a `val` or `lazy val` because you are instantiating a play Router and not a
    // classic request handler
    lazy val sockjs = SockJSRouter.using[String] { request =>

        // Log events to the console
        val in = Iteratee.foreach[String](println).map { _ =>
          println("Disconnected")
        }

        // Send a single 'Hello!' message and close
        val out = Enumerator("Hello SockJS!") >>> Enumerator.eof

        (in, out)
    }
}
```

and in route.conf define the route:

```scala

# Using Play sub routes include syntax `->`, map /foo url to SockJS router
->      /foo                  controllers.Application.sockjs

```

##### Extending SockJSRouter trait:

```scala
package controllers

import play.api.mvc._
import play.api.libs.iteratee._
import play.sockjs.api._

// extends or mixin SockJSRouter trait
object SockJSController extends SockJSRouter {

  // to handle a SockJS request override sockjs method
  def sockjs = SockJS.using[String] { request =>

    // Log events to the console
    val in = Iteratee.foreach[String](println).map { _ =>
      println("Disconnected")
    }

    // Send a single 'Hello!' message and close
    val out = Enumerator("Hello SockJS!") >>> Enumerator.eof

    (in, out)
  }

}
```

and in route.conf define the path to the controller:

```scala

# Using Play sub routes include syntax `->`, map /foo url to SockJS controller
->      /foo                  controllers.SockJSController

```

Finally connect with the javascript client:

```javascript
<script src="//cdn.jsdelivr.net/sockjs/1.0.3/sockjs.min.js"></script>

<script>
   var sock = new SockJS('http://localhost:9000/foo');
   sock.onopen = function() {
       console.log('open');
   };
   sock.onmessage = function(e) {
       console.log('message', e.data);
   };
   sock.onclose = function() {
       console.log('close');
   };
</script>
```

For client usage and configuration you can read more [here](https://github.com/sockjs/sockjs-client#getting-started)

##### Configure underlying SockJS server

It's possible to change SockJS server side settings such as connection heartbeat or
session timeout.

When using SockJSRouter builder:

```scala
package controllers

import scala.concurrent.duration._

import play.api.mvc._
import play.api.libs.iteratee._
import play.sockjs.api._

object Application extends Controller {

    def index = Action {
        Ok("It Works!")
    }

    // it's possible to change default settings
    lazy val sockjs = SockJSRouter(_.websocket(false).heartbeat(55 seconds)).using[String] { request =>
        ...
    }

    // or to pass a new SockJSSettings instance
    lazy val sockjs = SockJSRouter(SockJSSettings(websocket = false, heartbeat = 55 seconds)).using[String] { request =>
        ...
    }

    // or to pass a new SockJSServer instance
    lazy val sockjs = SockJSRouter(SockJSServer(...)).using[String] { request =>
        ...
    }
}
```

When extending SockJSRouter:

```scala
package controllers

import scala.concurrent.duration._

import play.api.mvc._
import play.sockjs.api._

// mixin SockJSRouter trait with your controller
object SockJSController extends Controller with SockJSRouter {

  // override this method to specify a different SockJSServer instance with custom settings
  override val server = SockJSServer(SockJSSettings(websocket = false, heartbeat = 55 seconds))

  // here goes the request handler
  def sockjs = SockJS.using[String] { request =>
    ...
  }

}
```

Note: each SockJSRouter will have is own SockJSServer

## Java API

Here is a short example of how to implement a SockJS endpoint in Java (for Java8 see below):

```java
package controllers;

import play.libs.F;
import play.mvc.*;

import play.sockjs.*;

public class Application extends Controller {

    public static SockJSRouter hello = new SockJSRouter() {

        // override sockjs method
        public SockJS sockjs() {
            return new SockJS() {

                // Called when the SockJS Handshake is done.
                public void onReady(SockJS.In in, SockJS.Out out) {

                    // For each event received on the socket,
                    in.onMessage(new Callback<String>() {
                        public void invoke(String event) {

                            // Log events to the console
                            System.out.println(event);

                        }
                    });

                    // When SockJS connection is closed.
                    in.onClose(new Callback0() {
                        public void invoke() {

                            System.out.println("Disconnected");

                        }
                    });

                    // Send a single 'Hello!' message
                    out.write("Hello!");

                }

            };
        }
    }

}
```

in route.conf define the route:

```scala

# Using Play sub routes include syntax `->`, map /foo url to SockJS router
->      /hello                  controllers.Application.hello

```

To configure it you can use @SockJS.Settings annotation:

```java
package controllers;

import play.libs.F;
import play.mvc.*;

import play.sockjs.*;

public class Application extends Controller {

    public static SockJSRouter hello = new SockJSRouter() {

        @SockJS.Settings(
            cookies = CookieCalculator.JSESSIONID.class,
            websocket = false,
            heartbeat = 55000 // duration in milliseconds
        )
        public SockJS sockjs() {
            return new SockJS() {...}
        }

    }

}
```

### Java 8 API

If you are using Java 8 you can take advantage of Lambda Expressions (api contribution by [Ariel Scarpinelli](https://github.com/arielscarpinelli)): 

```java
package controllers;

import play.mvc.*;

import play.sockjs.*;

public class Application extends Controller {

    // SockJS endpoint handler with default configuration:
    public static SockJSRouter hello = SockJSRouter.whenReady((in, out) -> {

    	// Log each event received on the socket to the console
        in.onMessage(System.out::println);

        // When SockJS connection is closed.
        in.onClose(() -> System.out.println("Disconnected"));

        // Send a single 'Hello!' message
        out.write("Hello!");

    });
    
    // and if default configuration isn't enough:
    public static SockJSRouter helloNoWebSocket = SockJSRouter.withWebSocket(false).whenReady((in, out) -> {    
        ...
    });

}
```