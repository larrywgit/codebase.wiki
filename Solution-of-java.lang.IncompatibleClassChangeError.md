 
### The issue: 
After deployment of AMC and enabling jax-rs2.0 in weblogic, every service request ends up in a failure with trace:
java.lang.IncompatibleClassChangeError: Implementing class
	at java.lang.ClassLoader.defineClass1(Native Method)
	at java.lang.ClassLoader.defineClass(ClassLoader.java:791)
	at java.security.SecureClassLoader.defineClass(SecureClassLoader.java:142)
	at weblogic.utils.classloaders.GenericClassLoader.defineClass(GenericClassLoader.java:412)
	at weblogic.utils.classloaders.GenericClassLoader.findLocalClass(GenericClassLoader.java:366)
	at weblogic.utils.classloaders.GenericClassLoader.findClass(GenericClassLoader.java:318)
	at java.lang.ClassLoader.loadClass(ClassLoader.java:423)
	at java.lang.ClassLoader.loadClass(ClassLoader.java:356)
	at weblogic.utils.classloaders.GenericClassLoader.loadClass(GenericClassLoader.java:186)
	at org.glassfish.jersey.server.internal.scanning.AnnotationAcceptingListener.<init>(AnnotationAcceptingListener.java:142)
	at org.glassfish.jersey.server.internal.scanning.AnnotationAcceptingListener.newJaxrsResourceAndProviderListener(AnnotationAcceptingListener.java:114)
	at org.glassfish.jersey.server.ResourceConfig.scanClasses(ResourceConfig.java:875)
	at org.glassfish.jersey.server.ResourceConfig._getClasses(ResourceConfig.java:840)
	at org.glassfish.jersey.server.ResourceConfig.getClasses(ResourceConfig.java:755)
	at org.glassfish.jersey.server.ResourceConfig$WrappingResourceConfig._getClasses(ResourceConfig.java:1113)
	at org.glassfish.jersey.server.ResourceConfig.getClasses(ResourceConfig.java:755)
	at org.glassfish.jersey.server.ResourceConfig$RuntimeConfig.<init>(ResourceConfig.java:1171)
	at org.glassfish.jersey.server.ResourceConfig$RuntimeConfig.<init>(ResourceConfig.java:1144)
	at org.glassfish.jersey.server.ResourceConfig.createRuntimeConfig(ResourceConfig.java:1140)
	at org.glassfish.jersey.server.ApplicationHandler.<init>(ApplicationHandler.java:299)
	at org.glassfish.jersey.servlet.WebComponent.<init>(WebComponent.java:311)
	at org.glassfish.jersey.servlet.ServletContainer.init(ServletContainer.java:169)
	at org.glassfish.jersey.servlet.ServletContainer.init(ServletContainer.java:359)
	at javax.servlet.GenericServlet.init(GenericServlet.java:240)
	at weblogic.servlet.internal.StubSecurityHelper$ServletInitAction.run(StubSecurityHelper.java:337)
	at weblogic.servlet.internal.StubSecurityHelper$ServletInitAction.run(StubSecurityHelper.java:288)
	at weblogic.security.acl.internal.AuthenticatedSubject.doAs(AuthenticatedSubject.java:321)
	at weblogic.security.service.SecurityManager.runAs(SecurityManager.java:120)
	at weblogic.servlet.provider.WlsSubjectHandle.run(WlsSubjectHandle.java:57)
	at weblogic.servlet.internal.StubSecurityHelper.initServletInstance(StubSecurityHelper.java:98)
	at weblogic.servlet.internal.StubSecurityHelper.createServlet(StubSecurityHelper.java:86)
	at weblogic.servlet.internal.StubLifecycleHelper.createOneInstance(StubLifecycleHelper.java:71)
	at weblogic.servlet.internal.StubLifecycleHelper.<init>(StubLifecycleHelper.java:57)
	at weblogic.servlet.internal.StubLifecycleHelper.<init>(StubLifecycleHelper.java:31)
	at weblogic.servlet.internal.ServletStubImpl.initStubLifecycleHelper(ServletStubImpl.java:660)
	at weblogic.servlet.internal.ServletStubImpl.prepareServlet(ServletStubImpl.java:600)
	at weblogic.servlet.internal.ServletStubImpl.getServlet(ServletStubImpl.java:408)
	at weblogic.servlet.internal.ServletStubImpl.execute(ServletStubImpl.java:300)
	at weblogic.servlet.internal.ServletStubImpl.execute(ServletStubImpl.java:243)
	at weblogic.servlet.internal.WebAppServletContext$ServletInvocationAction.wrapRun(WebAppServletContext.java:3432)
	at weblogic.servlet.internal.WebAppServletContext$ServletInvocationAction.run(WebAppServletContext.java:3402)
	at weblogic.security.acl.internal.AuthenticatedSubject.doAs(AuthenticatedSubject.java:321)
	at weblogic.security.service.SecurityManager.runAs(SecurityManager.java:120)
	at weblogic.servlet.provider.WlsSubjectHandle.run(WlsSubjectHandle.java:57)
	at weblogic.servlet.internal.WebAppServletContext.doSecuredExecute(WebAppServletContext.java:2285)
	at weblogic.servlet.internal.WebAppServletContext.securedExecute(WebAppServletContext.java:2201)
	at weblogic.servlet.internal.WebAppServletContext.execute(WebAppServletContext.java:2179)
	at weblogic.servlet.internal.ServletRequestImpl.run(ServletRequestImpl.java:1572)
	at weblogic.servlet.provider.ContainerSupportProviderImpl$WlsRequestExecutor.run(ContainerSupportProviderImpl.java:255)
	at weblogic.work.ExecuteThread.execute(ExecuteThread.java:311)
	at weblogic.work.ExecuteThread.run(ExecuteThread.java:263)

### Steps to nail down
* Root cause: java.lang.IncompatibleClassChangeError: Implementing class, meaning a base class changed from interface to a class
* At place: at org.glassfish.jersey.server.internal.scanning.AnnotationAcceptingListener.<init>(AnnotationAcceptingListener.java:142):
   this.classVisitor = new AnnotatedClassVisitor(null);

* The definition of AnnotatedClassVisitor was causing the issue   
 private final class AnnotatedClassVisitor implements ClassVisitor  
and  
 import org.objectweb.asm.ClassVisitor;

* So this means ClassVisitor has multiple definition in classpath, one interface, one class, probabaly due to different version
*  use the command to search for class org.objectweb.asm.ClassVisitor:   
_find e:/ d:/ c:/ -name '*.jar' -type f | xargs -i bash -c "jar -tf {}| tr /_
 _. | grep org.objectweb.asm.ClassVisitor && echo {}"|more _  
Result:
org.objectweb.asm.ClassVisitor.class
e:/amc/amc2/common/lib/asm-3.1.jar
org.objectweb.asm.ClassVisitor.class
e:/amc/amc2/common/lib/jcov.jar

*At this point it is clear that jcov.jar is causing the issue as it ebeded asm5 definition of org.objectweb.asm.ClassVisitor which conflict with the one defined in asm-3.1.jar 
  