Since SockJS uses different uri to support different transports it can not be instantiated as a classic Play action handler, instead it must be used inside a SockJSRouter. Each SockJSRouter can contain only one SockJS handler, however the application can contain as many SockJSRouter as you need.

Choose one of:
* [Scala API](#scala-api)
* [Java API](#java-api)

## Scala API

Note: to improve dependency injection support, since 0.5.x, the only way to define a SockJS endpoint is by extending `play.sockjs.api.SockJSRouter` trait. 

The handler API mirrors (as much as possible) the one provided by [Play 2.5](https://www.playframework.com/documentation/2.5.x/ScalaWebSockets). 

#### Handling with Akka Streams

```scala
package controllers

import akka.stream.scaladsl._

import play.api.mvc._
import play.api.libs.streams._
import play.sockjs.api._

// extends or mixin SockJSRouter trait
class SockJSController extends SockJSRouter {

  // to handle a SockJS request override sockjs method
  def sockjs = SockJS.accept[String, String] { request =>

    // Log events to the console
    val in = Sink.foreach[String](println)

    // Send a single 'Hello!' message and close
    val out = Source.single("Hello SockJS!")

    Flow.fromSinkAndSource(in, out)
  }

}
```

#### Handling with Akka Streams and actors

```scala
package controllers

import akka.actor._
import akka.stream.scaladsl._

import play.api.mvc._
import play.api.libs.streams._
import play.sockjs.api._

// extends or mixin SockJSRouter trait
class SockJSController @Inject() (implicit system: ActorSystem, materializer: Materializer) extends SockJSRouter {

  // to handle a SockJS request override sockjs method
  def sockjs = SockJS.accept[String, String] { request =>
    ActorFlow.actorRef(out => MySockJSActor.props(out))
  }

}

object MySockJSActor {
  def props(out: ActorRef) = Props(new MySockJSActor(out))
}

// Any messages received from the client will be sent to this Actor,
// and any messages sent to the actor `out` supplied by SockJS will be
// sent back to the client.
class MySockJSActor(out: ActorRef) extends Actor {
  def receive = {
    case msg: String =>
      out ! ("I received your message: " + msg)
  }
  
  override def postStop() = {
    // When the connection has closed, SockJS will stop the actor. 
    // This method can be overridden to clean up any resources.
  }
}
```

#### Handling with iteratees

```scala
package controllers

import play.api.mvc._
import play.api.libs.iteratee._
import play.sockjs.api._

// extends or mixin SockJSRouter trait
class SockJSController extends SockJSRouter {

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

#### Configuring route.conf

In route.conf define the path to the controller:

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

##### Configuring SockJS handler

It's possible to change SockJS server side settings such as connection heartbeat or
session timeout.

```scala
package controllers

import scala.concurrent.duration._

import play.api.mvc._
import play.sockjs.api._

// mixin SockJSRouter trait with your controller
class SockJSController extends Controller with SockJSRouter {

  // override this method to specify custom SockJSSettings
  override protected val settings = SockJSSettings(websocket = false, heartbeat = 55 seconds)

  // here goes the request handler
  def sockjs = SockJS.accept[String, String] { request =>
    ...
  }

}
```

By default play2-sockjs will use the materializer provided by `play.api.Application`, but it is possible
to pass a custom one by overriding the `materializer` method in SockJSRouter.

Note: each SockJSRouter will have is own settings and materializer.

#### Handling different type of messages

It is possible to serialize and deserialize SockJS frames to different types by implementing a custom `SockJS.MessageFlowTransformer`:

```scala
import play.api.libs.json._
import play.api.mvc._
import play.api.libs.streams._

import play.sockjs.api._

// InEvent and OutEvent are user defined case classes
implicit val inEventFormat = Json.format[InEvent]
implicit val outEventFormat = Json.format[OutEvent]

implicit val messageFlowTransformer = SockJS.MessageFlowTransformer.jsonMessageFlowTransformer[InEvent, OutEvent]

class SockJSController extends SockJSRouter {
  def sockjs = SockJS.accept[InEvent, OutEvent] { request =>
    ...
  }
}
```

play2-sockjs has built-in handlers for String and JsValue.

Note: while with WebSocket is possible to transfer binary data, with SockJS client is not possible yet, tough there is an issue open to add support for ArrayBuffer/Blob: https://github.com/sockjs/sockjs-client/issues/252

## Java API

Here are short examples of how to implement a SockJS endpoint in Java.

As for Scala, the handler API mirrors (as much as possible) the one provided by [Play 2.5](https://www.playframework.com/documentation/2.5.x/JavaWebSockets).

#### Handling with callbacks

```java
package controllers;

import play.sockjs.*;

public class SockJSRouterController extends SockJSRouter {

    // In case default settings are not enough
    @Override
    public SockJSSettings settings() {
        return  new SockJSSettings()
            .withWebsocket(false)
            .withStreamingQuota(4096);
    }

    // SockJS endpoint handler
    @Override
    public SockJS sockjs() { 
        SockJS.whenReady((in, out) -> {
    	    // Log each event received on the socket to the console
            in.onMessage(System.out::println);

            // When SockJS connection is closed.
            in.onClose(() -> System.out.println("Disconnected"));

            // Send a single 'Hello!' message
            out.write("Hello!");
        });
    }
}
```

#### Handling with actors

```java
package controllers;

import play.sockjs.*;

public class SockJSRouterController extends SockJSRouter {

    // In case default settings are not enough
    @Override
    public SockJSSettings settings() {
        return  new SockJSSettings()
            .withWebsocket(false)
            .withStreamingQuota(4096);
    }

    // SockJS endpoint handler
    @Override
    public SockJS sockjs() { 
        SockJS.withActor(MySockJSActor::props);
    }
}
```

```java
import akka.actor.*;

// Any messages received from the client will be sent to this Actor,
// and any messages sent to the actor `out` supplied by SockJS will be
// sent back to the client.
public class MySockJSActor extends UntypedActor {

    public static Props props(ActorRef out) {
        return Props.create(MySockJSActor.class, out);
    }

    private final ActorRef out;

    public MySockJSActor(ActorRef out) {
        this.out = out;
    }

    public void onReceive(Object message) throws Exception {
        if (message instanceof String) {
            out.tell("I received your message: " + message, self());
        }
    }

    public void postStop() throws Exception {
        // When the connection has closed, SockJS will stop the actor. 
        // This method can be overridden to clean up any resources.
    }
}
```

#### Configuring route.conf

```scala

# Using Play sub routes include syntax `->`, map /foo url to SockJS router
->      /hello                  controllers.SockJSRouterController

```