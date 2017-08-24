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

# 2

![default](https://user-images.githubusercontent.com/31262915/29647057-fe524bbc-88c1-11e7-9db9-9654fc5cac23.JPG)

## Issue 분석 

- 해당 'AutoConfigurationReportLoggingInitializer' 코드분석

```
public class AutoConfigurationReportLoggingInitializer
		implements ApplicationContextInitializer<ConfigurableApplicationContext> {

```

**'autoconfigurationreporlogginginitializer'class가  'ApplicationContext' interface를 implement**

- 'ConditionEvaluationReport' class 분석
**ApplicationContext에서 오류가 생기면 'ConditionEvaluationReport'를 활용하여 DEBUG할 수 있고, 어떤 기능이 추가되었는지 확인할 수 있는 class**

- 'ConditionEvaluationReport'를 활용하여 DEBUG 및 기능추가를 확인하는 'ApplicationContext' class를 implement하고 있는 'autoconfigurationreporlogginginitializer' class는 'autoconfigurationreporlogginginitializer'가 아닌 'ConditionEvaluationReportLoggingListener'로 Rename해야 함.



## 해당 name이 포함된 소스코드

### spring-boot-features.adoc

- spring-boot-docs/src/main/asciidoc/spring-boot-features.adoc

> "AutoconfigurationReportLoggingInitializer"

```
`org.springframework.boot.autoconfigure.logging.AutoConfigurationReportLoggingInitializer`.
```

### spring.factories

- spring-boot-autoconfigure/src/main/resources/META-INF/spring.factories

> "AutoconfigurationReportLoggingInitializer"

```
org.springframework.boot.autoconfigure.logging.AutoConfigurationReportLoggingInitializer
```

```
org.springframework.boot.autoconfigure.condition.ConditionEvaluationReportAutoConfigurationImportListener
```

### AutoConfigurationReportLoggingInitializer.java

- spring-boot-autoconfigure/src/main/java/org/springframework/boot/autoconfigure/logging/AutoConfigurationReportLoggingInitializer.java

> "AutoconfigurationReportLoggingInitializer"

```
public class AutoConfigurationReportLoggingInitializer
		implements ApplicationContextInitializer<ConfigurableApplicationContext> {

	private final Log logger = LogFactory.getLog(getClass());

	private ConfigurableApplicationContext applicationContext;

	private ConditionEvaluationReport report;

	@Override
	public void initialize(ConfigurableApplicationContext applicationContext) {
		this.applicationContext = applicationContext;
		applicationContext.addApplicationListener(new AutoConfigurationReportListener());
		if (applicationContext instanceof GenericApplicationContext) {
			// Get the report early in case the context fails to load
			this.report = ConditionEvaluationReport
					.get(this.applicationContext.getBeanFactory());
		}
	}

	protected void onApplicationEvent(ApplicationEvent event) {
		ConfigurableApplicationContext initializerApplicationContext = AutoConfigurationReportLoggingInitializer.this.applicationContext;
		if (event instanceof ContextRefreshedEvent) {
			if (((ApplicationContextEvent) event)
					.getApplicationContext() == initializerApplicationContext) {
				logAutoConfigurationReport();
			}
		}
		else if (event instanceof ApplicationFailedEvent) {
			if (((ApplicationFailedEvent) event)
					.getApplicationContext() == initializerApplicationContext) {
				logAutoConfigurationReport(true);
			}
		}
	}

	private void logAutoConfigurationReport() {
		logAutoConfigurationReport(!this.applicationContext.isActive());
	}

	public void logAutoConfigurationReport(boolean isCrashReport) {
		if (this.report == null) {
			if (this.applicationContext == null) {
				this.logger.info("Unable to provide auto-configuration report "
						+ "due to missing ApplicationContext");
				return;
			}
			this.report = ConditionEvaluationReport
					.get(this.applicationContext.getBeanFactory());
		}
		if (!this.report.getConditionAndOutcomesBySource().isEmpty()) {
			if (isCrashReport && this.logger.isInfoEnabled()
					&& !this.logger.isDebugEnabled()) {
				this.logger.info(String
						.format("%n%nError starting ApplicationContext. To display the "
								+ "auto-configuration report re-run your application with "
								+ "'debug' enabled."));
			}
			if (this.logger.isDebugEnabled()) {
				this.logger.debug(new ConditionEvaluationReportMessage(this.report));
			}
		}
	}

	private class AutoConfigurationReportListener implements GenericApplicationListener {

		@Override
		public int getOrder() {
			return Ordered.LOWEST_PRECEDENCE;
		}

		@Override
		public boolean supportsEventType(ResolvableType resolvableType) {
			Class<?> type = resolvableType.getRawClass();
			if (type == null) {
				return false;
			}
			return ContextRefreshedEvent.class.isAssignableFrom(type)
					|| ApplicationFailedEvent.class.isAssignableFrom(type);
		}

		@Override
		public boolean supportsSourceType(Class<?> sourceType) {
			return true;
		}

		@Override
		public void onApplicationEvent(ApplicationEvent event) {
			AutoConfigurationReportLoggingInitializer.this.onApplicationEvent(event);
		}

	}

}
```

```
protected void onApplicationEvent(ApplicationEvent event) {
		ConfigurableApplicationContext initializerApplicationContext = AutoConfigurationReportLoggingInitializer.this.applicationContext;
		if (event instanceof ContextRefreshedEvent) {
			if (((ApplicationContextEvent) event)
					.getApplicationContext() == initializerApplicationContext) {
				logAutoConfigurationReport();
			}
		}
		else if (event instanceof ApplicationFailedEvent) {
			if (((ApplicationFailedEvent) event)
					.getApplicationContext() == initializerApplicationContext) {
				logAutoConfigurationReport(true);
			}
		}
	}
```

```
public void onApplicationEvent(ApplicationEvent event) {
			AutoConfigurationReportLoggingInitializer.this.onApplicationEvent(event);
		}
```

> "ConditionEclauationReport"

```
import org.springframework.boot.autoconfigure.condition.ConditionEvaluationReport;
```

```
private ConditionEvaluationReport report;
```

```
this.report = ConditionEvaluationReport
					.get(this.applicationContext.getBeanFactory());
```

```
this.report = ConditionEvaluationReport
					.get(this.applicationContext.getBeanFactory());
```

### AutoConfigurationReportLoggingInitializerTests.java

- spring-boot-autoconfigure/src/test/java/org/springframework/boot/autoconfigure/logging/AutoConfigurationReportLoggingInitializerTests.java

> "AutoconfigurationReportLoggingInitializer"

```
private AutoConfigurationReportLoggingInitializer initializer = new AutoConfigurationReportLoggingInitializer();
```

> "ConditionEvlauationReport"

```
import org.springframework.boot.autoconfigure.condition.ConditionEvaluationReport;
```

```
ConditionEvaluationReport.get(context.getBeanFactory())
```

```
assertThat(context.getBean(ConditionEvaluationReport.class)).isNotNull();
```

## 3
- ISSUE
![1](https://user-images.githubusercontent.com/31106330/29652727-bc139678-88e1-11e7-86ac-3df24dbbd34d.JPG)

- Path of Issue
![default](https://user-images.githubusercontent.com/31106330/29652720-b63dff9a-88e1-11e7-8639-9836f9fdd791.JPG)

- Issue 적용 가능 코드
![1](https://user-images.githubusercontent.com/31106330/29652723-b7c229b8-88e1-11e7-9c41-84c9492ce80f.JPG)