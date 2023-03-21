# How the javadoc validation test works

## This is an attempt to document the process I'm not familiar with : so please fix if anything here is wrong or incomplete!

## Test artifacts

Javadoc errors are logged under "[Javadoc Logs](https://download.eclipse.org/eclipse/downloads/drops4/R-4.27-202303020300/logs.php#javadoc)" page on each platform build, like in [4.27](https://download.eclipse.org/eclipse/downloads/drops4/R-4.27-202303020300/testResults.php).

If the javadoc error files are not empty, [org.eclipse.releng.tests.BuildTests.testJavadocLogs](https://github.com/eclipse-platform/eclipse.platform.releng/blob/38cbc6b6faa2bc247781505be810333e6496bd32/bundles/org.eclipse.releng.tests/src/org/eclipse/releng/tests/BuildTests.java#L299) will report a fail.

## TODO

How the build is triggered and where to find tasks output which produce error files like `jdt.doc.isv.javadoc.txt`

## Expected flow

Javadoc generation uses a independent javadoc executable and runs as a separate process. 
One need to add all the required dependencies in the classpath used by javadoc executable. 
This done in the <project>Options.txt files inside documentation bundles projects.
The projects are under https://github.com/eclipse-platform/eclipse.platform.common/tree/master/bundles

Example https://github.com/eclipse-platform/eclipse.platform.common/pull/19/files

See also https://wiki.eclipse.org/How_to_add_things_to_the_Eclipse_doc
