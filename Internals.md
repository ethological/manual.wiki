<html><body>
<!--StartFragment--><p>When preventing reverse engineering, having a great understanding of 
the VM's internals is crucial. This section delves into the inner 
workings of the JVM.</p>
<div class="markdown-heading"><h2 class="heading-element">Class File Structure</h2><a id="user-content-class-file-structure" class="anchor" aria-label="Permalink: Class File Structure" href="https://github.com/aubreyrs/jvm-manual/wiki/JVM%E2%80%90Internals#class-file-structure"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p>.class
 files are the cornerstone of Java's "write once, run anywhere" 
philosophy. It's a binary file containing bytecode that the JVM can 
execute.</p>

Field | Type | Description
-- | -- | --
Magic Number | u4 | Always 0xCAFEBABE, identifies a valid .class file.
Version Info | u2, u2 | Minor version (u2), followed by major version (u2), indicating the class file format version (e.g., Java 17 uses major version 61).
Constant Pool | u2 + cp_info[] | Constant pool count (u2), followed by a variable-sized  array of constant pool entries. These include strings, method/field  references, class names, etc.
Access Flags | u2 | Indicates if the class is public, final, abstract, etc. (e.g., 0x0021 for a public super class).
This Class | u2 | Index into the constant pool, referring to the CONSTANT_Class_info representing the fully qualified name of this class.
Super Class | u2 | Index into the constant pool, referring to the CONSTANT_Class_info representing the fully qualified name of the superclass (0 for java.lang.Object).
Interfaces Count | u2 | The number of interfaces implemented by this class, followed by an array of u2 indices pointing to CONSTANT_Class_info entries.
Fields Count | u2 | The number of fields declared by this class, followed by field  entries containing access flags, a name index, a descriptor index, and  attributes.
Methods Count | u2 | The number of methods declared by this class, followed by method  entries containing access flags, a name index, a descriptor index, and  attributes (like Code).
Attributes Count | u2 | The number of class-level attributes, followed by variable-sized attributes, including SourceFile, InnerClasses, Deprecated, and others.


<div class="markdown-heading"><h2 class="heading-element">ClassLoader</h2><a id="user-content-classloader" class="anchor" aria-label="Permalink: ClassLoader" href="https://github.com/aubreyrs/jvm-manual/wiki/JVM%E2%80%90Internals#classloader"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p>The
 ClassLoader is a crucial component of the JVM, responsible for loading 
Java classes and interfaces into the JVM Runtime environment</p>
<div class="markdown-heading"><h3 class="heading-element">ClassLoader Hierarchy</h3><a id="user-content-classloader-hierarchy" class="anchor" aria-label="Permalink: ClassLoader Hierarchy" href="https://github.com/aubreyrs/jvm-manual/wiki/JVM%E2%80%90Internals#classloader-hierarchy"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><ol>
<li>Bootstrap ClassLoader:
<ul>
<li>Written in native code (C++)</li>
<li>Loads core Java classes from rt.jar</li>
<li>Parent of all other ClassLoaders</li>
<li>Not visible to Java code (null in Java)</li>
</ul>
</li>
<li>Extension ClassLoader:
<ul>
<li>Loads classes from ext directory</li>
<li>Child of Bootstrap ClassLoader</li>
</ul>
</li>
<li>Application ClassLoader:
<ul>
<li>Loads classes from application classpath</li>
<li>Child of Extension ClassLoader</li>
<li>Default loader for application classes</li>
</ul>
</li>
</ol>
<div class="markdown-heading"><h3 class="heading-element">Class Loading Process</h3><a id="user-content-class-loading-process" class="anchor" aria-label="Permalink: Class Loading Process" href="https://github.com/aubreyrs/jvm-manual/wiki/JVM%E2%80%90Internals#class-loading-process"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><ol>
<li>Loading:
<ul>
<li>Reads .class file</li>
<li>Generates binary data</li>
<li>Creates a Class object</li>
</ul>
</li>
<li>Linking:
a. Verification:
<ul>
<li>Ensures bytecode is valid and adheres to JVM specifications</li>
<li>Checks for memory and stack overflow issues
b. Preparation:</li>
<li>Allocates memory for class variables</li>
<li>Initializes fields to default vqlues
c. Resolution:</li>
<li>Replaces symbolic references with direct references</li>
</ul>
</li>
<li>Initialization:
<ul>
<li>Executes static initializers and initializes static fields</li>
</ul>
</li>
</ol>
<div class="markdown-heading"><h3 class="heading-element">Delegation Model</h3><a id="user-content-delegation-model" class="anchor" aria-label="Permalink: Delegation Model" href="https://github.com/aubreyrs/jvm-manual/wiki/JVM%E2%80%90Internals#delegation-model"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p>ClassLoaders follow the delegation principle:</p>
<ol>
<li>Check if class is already loaded</li>
<li>If not, delegate to parent ClassLoader</li>
<li>If parent fails, attempt to load the class itself</li>
</ol>
<p>This ensures a hierarchical approach to class loading.</p><!--EndFragment-->
</body>
</html>