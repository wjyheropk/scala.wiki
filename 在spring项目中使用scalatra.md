So say part of your application is developed in Java, wired together by Spring while the front-end is done with Scalatra (2.2). How to get your Spring components wired into your Scalatra controllers?
First, define a ContextLoaderListener in your web.xml which boots up your Spring context. This is additional to the ScalatraListener:

    <web-app xmlns="http://java.sun.com/xml/ns/javaee"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_3_0.xsd"
             version="3.0">
        <listener>
            <listener-class>org.springframework.web.context.**ContextLoaderListener**</listener-class>
        </listener>
        <listener>
            <listener-class>org.scalatra.servlet.**ScalatraListener**</listener-class>
        </listener>
    </web-app>

Add the dependency as a constructor argument for your controller:

    class ClientRESTController(clientQueryRepository: ClientQueryRepository) extends ScalatraServlet  {
    ..
    }

And finally get a reference to the Spring bean in your ScalaBootstrap and pass it on to the controller:

    class ScalatraBootstrap extends LifeCycle {
      override def init(context: ServletContext) {
        def applicationContext = WebApplicationContextUtils.getWebApplicationContext(context)
        def ClientQueryRepository = applicationContext.getBean(classOf[ClientQueryRepository])
        context mount (new ClientRESTController(ClientQueryRepository), "/api/*")
      }
    }
    
And voila, your ScalaBootstrap takes care of looking up the dependency while your controller is still free of any Spring references and thus still easily testable.