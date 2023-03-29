# How the javadoc validation test works

## This is an attempt to document the process I'm not familiar with 

**please fix if anything here is wrong or incomplete!**

## Test artifacts

Javadoc errors are logged under "[Javadoc Logs](https://download.eclipse.org/eclipse/downloads/drops4/R-4.27-202303020300/logs.php#javadoc)" page on each platform build, like in [4.27](https://download.eclipse.org/eclipse/downloads/drops4/R-4.27-202303020300/testResults.php).

If the javadoc error files are not empty, [org.eclipse.releng.tests.BuildTests.testJavadocLogs](https://github.com/eclipse-platform/eclipse.platform.releng/blob/38cbc6b6faa2bc247781505be810333e6496bd32/bundles/org.eclipse.releng.tests/src/org/eclipse/releng/tests/BuildTests.java#L299) will report a fail.

The logs about javadoc execution itself are under "[Release engineering build logs](https://download.eclipse.org/eclipse/downloads/drops4/R-4.27-202303020300/buildlogs.php)" and there under "[mb220_buildSdkPatch.sh.log](https://download.eclipse.org/eclipse/downloads/drops4/R-4.27-202303020300/buildlogs/mb220_buildSdkPatch.sh.log)".


## Touch_doc_bundles

There is some undocumented jenkins Job / build step that seem to be required to properly regenerate javadoc:
https://ci.eclipse.org/releng/job/Touch_doc_bundles/

This "touches" tree files in doc bundles, see https://github.com/eclipse-platform/eclipse.platform.common/commit/d9a126d592dd84a1805b2d0e8ef80bfcaeba6cff

## TODO

How the build is triggered and where to find tasks output which produce error files like `jdt.doc.isv.javadoc.txt`

## Expected flow

Javadoc generation uses a independent javadoc executable and runs as a separate process. 
One need to add all the required dependencies in the classpath used by javadoc executable. 
This done in the <project>Options.txt files inside documentation bundles projects.
The projects are under https://github.com/eclipse-platform/eclipse.platform.common/tree/master/bundles

Example https://github.com/eclipse-platform/eclipse.platform.common/pull/19/files

See also https://wiki.eclipse.org/How_to_add_things_to_the_Eclipse_doc

Source code for javadoc bundles is located at https://github.com/eclipse-platform/eclipse.platform.common.
javadoc is generated using ant script `buildDoc.xml` located in each of the java doc plugin source. we use eclipse antrunner to run this script.
The specific location where we actually generate is https://github.com/eclipse-platform/eclipse.platform.common/blob/54455a117960237d69a9d840e61872641cafdaaa/bundles/org.eclipse.jdt.doc.isv/buildDoc.xml#L141. The javadoc executable will generate a doc.bin.log file with all the errors javadoc executable found. This gets renamed appropriately with this line https://github.com/eclipse-platform/eclipse.platform.releng.aggregator/blob/1bbda0a96dc04e93bdc1bb91813a5d98b5659653/cje-production/mbscripts/mb300_gatherEclipseParts.sh#L247

## How to reproduce build locally

*This is work in progress*

1) Build SDK
2) After that, see mb220_buildSdkPatch.sh and JenkinsJobs/Builds/I_build.groovy
3) Run something like below (to be tested)
```
export MAVEN_OPTS="-Xmx6G"
export CJE_ROOT="/path/to/eclipse.platform.releng.aggregator/eclipse.platform.releng.aggregator/cje-production"
export logDir="$CJE_ROOT/buildlogs"
mkdir -p $logDir
cd /path/to/eclipse.platform.releng.aggregator/eclipse.platform.releng.aggregator/cje-production/mbscripts
./mb220_buildSdkPatch.sh $CJE_ROOT/buildproperties.shsource 2>&1 | tee $logDir/mb220_buildSdkPatch.sh.log
```
