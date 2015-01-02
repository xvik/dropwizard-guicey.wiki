Dropwizard-guicey supports custom [Guice Injectors](http://google.github.io/guice/api-docs/latest/javadoc/index.html?com/google/inject/Injector.html) allowing integration with 3rd-party Guice libraries that leverage custom injectors to extend Guice. This guide demonstrates how to fully integrate [Netflix Governator](https://github.com/Netflix/governator) with dropwizard-guicey including Governator lifecycle management.

## Dependencies

First, we need to include the Netflix Governator dependency within our project. For a Gradle project, a minimum dependency set may look something like this:

```groovy
dependencies {
    compile "ru.vyarus:dropwizard-guicey:${dwGuiceyVersion}"
    compile "com.netflix.governator:governator:${governatorVersion}"
}
```

Declaring the `${dwGuiceyVersion}` and `${governatorVersion}` values are an exercise left for the reader.

## Custom InjectorFactory

Our next step is to create a custom [Injector Factory](https://github.com/xvik/dropwizard-guicey/blob/master/src/main/java/ru/vyarus/dropwizard/guice/injector/InjectorFactory.java) similar to the advice in the [Governator Quick Start guide](https://github.com/Netflix/governator/wiki/Getting-Started#quick-start):

```java
public class GovernatorInjectorFactory implements InjectorFactory {
    public Injector createInjector(final Stage stage, final Iterable<? extends Module> modules) {
        return LifecycleInjector.builder().withModules(modules).inStage(stage).build().createInjector();
    }
}
```

As an `InjectorFactory`, we can then configure the bundle to use the Governator injector:

```java
@Override
void initialize(Bootstrap<TestConfiguration> bootstrap) {
    bootstrap.addBundle(GuiceBundle.<TestConfiguration> builder()
            .injectorFactory(new GovernatorInjectorFactory())
            .enableAutoConfig("package.to.scan")
            .modules(new MyModule())
            .build()
    );
}
```
## Governator Lifecycle
Many Governator enhancements are only available when the Governator [LifecycleManager](http://netflix.github.io/governator/javadoc/index.html?com/netflix/governator/lifecycle/LifecycleManager.html) is properly [started and closed](https://github.com/Netflix/governator/wiki/Getting-Started#just-a-bit-more) with the application. Dropwizard's [managed objects](http://dropwizard.io/manual/core.html#managed-objects) make this a simple task.

### ManagedGovernator Class

We first need a class to register as a managed object. Such a trivial class is not included with dropwizard-guicey to avoid unnecessary coupling to Governator:

```java
import io.dropwizard.lifecycle.Managed;
import ru.vyarus.dropwizard.guice.GuiceBundle;
import com.netflix.governator.lifecycle.LifecycleManager;

public class ManagedGovernator implements Managed {

    private LifecycleManager manager;

    public ManagedGovernator() {
        manager = GuiceBundle.getInjector().getInstance(LifecycleManager.class);
    }

    @Override
    public void start() throws Exception {
        manager.start();
    }

    @Override
    public void stop() throws Exception {
        manager.close();
    }
}

```

With dropwizard-guicey, the `GuiceBundle.getInjector().getInstance(LifecycleManager.class)` returns an instance of the `Injector` the bundle created from our `GovernatorInjectorFactory` above at a point in the overall Guice lifecycle where `LifecycleManager.start()` may still be called. This is important to note as an advantage to dropwizard-guicey, because other Dropwizard/Guice integration implementations are known not to behave this way (thereby preventing full use of Governator with those implementations).

### Configuring Dropwizard
Now that we have our `ManagedGovernator`, we can configure Dropwizard to manage it. This will ensure that the `LifecycleManager.start()` and `LifecycleManager.close()` methods are called at the appropriate time in Dropwizard's lifecycle. This enables all sorts of [Governator goodies](https://github.com/Netflix/governator/wiki/Lifecycle-Management).

```java
public void run(final HelloWorldConfiguration configuration, final Environment environment) throws IOException {
    // Add Governator lifecycle support.
    environment.lifecycle().manage(new ManagedGovernator());
}
```

Alternatively (and more idiomatic with dropwizard-guicey), we can leverage [ManagedInstaller](https://github.com/xvik/dropwizard-guicey/blob/master/src/main/java/ru/vyarus/dropwizard/guice/module/installer/feature/ManagedInstaller.java) to either manually register or package-scan for our `ManagedGovernator` class. Refer to the main [README](https://github.com/xvik/dropwizard-guicey/blob/master/README.md) for details on utilizing this feature.