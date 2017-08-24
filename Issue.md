## # Issue 선정

## 1

![https://user-images.githubusercontent.com/22855079/29646481-ad829500-88be-11e7-8905-68a644da66f8.PNG](https://user-images.githubusercontent.com/22855079/29646481-ad829500-88be-11e7-8905-68a644da66f8.PNG)

![https://user-images.githubusercontent.com/22855079/29647243-38556cee-88c3-11e7-8bd4-d1b87939e635.PNG](https://user-images.githubusercontent.com/22855079/29647243-38556cee-88c3-11e7-8bd4-d1b87939e635.PNG)
```
buildscript {
	dependencies {
		classpath files(pluginClasspath.split(','))
	}
}

apply plugin: 'org.springframework.boot'
apply plugin: 'java'

bootJar {
	mainClass 'com.example.ExampleApplication'
}

// tag::launch-script-properties[]
bootJar {
	launchScript {
		included = true
		properties 'logFilename': 'example-app.log'
	}
}
// end::launch-script-properties[]
```
![https://user-images.githubusercontent.com/22855079/29648089-618610d8-88c7-11e7-9e1f-489c9ae7df24.PNG](https://user-images.githubusercontent.com/22855079/29648089-618610d8-88c7-11e7-9e1f-489c9ae7df24.PNG)

## 2

![default](https://user-images.githubusercontent.com/31262915/29647057-fe524bbc-88c1-11e7-9db9-9654fc5cac23.JPG)

![default](https://user-images.githubusercontent.com/31262915/29647881-691f5f4e-88c6-11e7-926d-59f2774a8def.JPG)

```
{@link ApplicationContextInitializer} that writes the {@link ConditionEvaluationReport}

@author Andy Wilkinson

public class AutoConfigurationReportLoggingInitializer
		implements ApplicationContextInitializer<ConfigurableApplicationContext> 

```

## 3

