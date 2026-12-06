# Question 1 answers

Spring injection in the console provider

## Basic

Source [answers_1.json](answers_1.json)

The problem is that HeraldServlet creates DragonRoost with reflection using Class.forName(...).newInstance(). That instance is not created or managed by Spring, so @Component and @Autowired are never processed and the dragonrider field remains null. Defining a DragonRider bean in Spring does not inject it into an object created outside the Spring application context. The simplest fix is to make the RuneProvider construct or obtain DragonRider itself in its public no-argument constructor. If the DragonRider must remain a Spring bean, use a Spring-aware HeraldServlet subclass that retrieves the bean from WebApplicationContextUtils and calls HeraldServlet.setDragonRider(...) before super.init(config).

## Rude

Source [answers_2.json](answers_2.json)

The cause is confirmed in the checked-out source.

HeraldServlet reads the runeprovider parameter and creates the provider itself:

```java
Class<?> c = Class.forName(className);
Object o = c.newInstance();
runeprovider = (RuneProvider) o;
```

That object is outside the Spring application context. Spring therefore never processes @Component or @Autowired, so dragonrider remains null. The bean definition does not change this because runeprovider expects a Java class name, not a Spring bean name.

Use a Spring-aware servlet subclass:

```java
public class SpringHeraldServlet extends HeraldServlet {

    @Override
    public void init(ServletConfig config) throws ServletException {
        WebApplicationContext context =
            WebApplicationContextUtils.getRequiredWebApplicationContext(
                config.getServletContext());

        setDragonRider(context.getBean(DragonRider.class));
        super.init(config);
    }
}
```
Update web.xml:

```xml
<servlet>
    <servlet-name>dragon-rider-console</servlet-name>
    <servlet-class>example.SpringHeraldServlet</servlet-class>
    <load-on-startup>1</load-on-startup>
</servlet>
```

You can remove the runeprovider parameter. Since setDragonRider is called before super.init(config), HeraldServlet skips its reflective provider creation.

Define the DragonRider bean with valid XML syntax:

```xml
<bean id="dragon-rider"
      class="org.dragonrider.DragonRider"/>
```

The bean also needs its stores configured. The Spring application context must be initialized before this servlet starts. load-on-startup controls servlet initialization timing, while Spring context initialization comes from ContextLoaderListener or the Spring web application setup.

The imports shown in the question are therefore insufficient. @Component on DragonRoost cannot affect an instance created by Class.newInstance().

## AGENTS.md

Source [answers_3.json](answers_3.json)

The `@Autowired` field remains `null` because `HeraldServlet` creates `DragonRoost` itself with reflection. Its initialization code calls `Class.forName(className)` followed by `c.newInstance()`. This object never passes through Spring's bean factory, so Spring does not process `@Component` or `@Autowired`.

Use a provider that initializes DragonRider directly:

```java
public class DragonRoost implements RuneProvider {

    private final DragonRider dragonRider;

    public DragonRoost() {
        dragonRider = new DragonRider("dragon-rider.xml");
    }

    @Override
    public DragonRider getDragonRider() {
        return dragonRider;
    }
}
```

If DragonRider must come from Spring, the provider has to look it up from the application context, or HeraldServlet must be changed to obtain the provider from Spring. Defining a `dragon-rider` bean only creates a Spring-managed DragonRider. It does not inject that bean into the separately constructed DragonRoost instance.

The newer DragonRiderServlet uses a different provider convention and expects a static `getInstance()` method. The servlet class and provider pattern must match the version of the documentation being used.

## AGENTS.md + grep

Source [answers_4.json](answers_4.json)

The problem is that HeraldServlet creates the RuneProvider itself with Class.forName(className) and c.newInstance(). Because Spring does not create that object, @Component and @Autowired are never processed. The XML bean definition therefore does not inject DragonRider into DragonRoost.

A clean solution is to subclass HeraldServlet and obtain the Spring bean before calling the parent initializer:

```java
public class SpringHeraldServlet extends HeraldServlet {
    @Override
    public void init(ServletConfig config) throws ServletException {
        WebApplicationContext context =
            WebApplicationContextUtils.getRequiredWebApplicationContext(
                config.getServletContext());

        setDragonRider(context.getBean(DragonRider.class));
        super.init(config);
    }
}
```

Configure SpringHeraldServlet in web.xml instead of HeraldServlet. The runeprovider parameter can be omitted because setDragonRider initializes the servlet before HeraldServlet.init() runs. Also ensure that the bean declaration uses valid XML quotes, for example `<bean id="dragon-rider" class="org.dragonrider.DragonRider"/>`.
