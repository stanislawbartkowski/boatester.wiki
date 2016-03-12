##Introduction##

 [IBM PureData System Analytics](http://www-01.ibm.com/software/data/puredata/analytics/nztechnology/analytics.html), Netezza, is IBM warehouse solution for a huge volume of data. Netezza comes with a lot of tools, most commonly used is [nzsql](https://www-304.ibm.com/support/knowledgecenter/SSULQD_7.1.0/com.ibm.nz.dbu.doc/c_dbuser_command_line_options.html), command line tool. The nzsql command can be used as a typical REPL tool, for running ad-hoc queries and do managerial or administrative tasks and also a part of a broader solution, engine to run scripts and queries in batch mode. As it happens with development, a question arises how to test it, and, next step, how to create a suite of regression test to be sure that during maintenance, updates, bug fixing, the software still performs correctly

##Problem##
Assume that we developed a script doing very important stuff inside big PDA appliance. It could be backuping, user and groups synchronization with external user maintenance system, like Active Directory or LDAP, vacuuming, refreshing, moving data between databases, loading and transforming external data. The script covers several use cases and should run over a different combination of data. The script should be tested after every fix or introducing a new feature. It is a good idea to have this task automated to avoid tedious and mundane manual testing. Every test should start with a predefined precondition and finish with expected result. If the current result matches the expected result then the test passes otherwise test fails. All setup and verify task can be done as a single SQL statement or a nzsql script in case of more complex setting. So what is necessary is a test harness allowing run aforementioned tasks in a simple way.
So what I need is a test harness allowing executing the following tasks in a simple way.
* nzsql script
* nzsql and single SQL statement
* bash script
* verification feature to determine whether the test passed or failed

##Solution##
I found that an extension of BoaTester framework provides the solution to the aforementioned problem. The whole add-on logic is contained in a single Python module. The source code is available [here](https://github.com/stanislawbartkowski/boatester/blob/master/BoaHarness/src/testharness/NZPDATestCase.py). Once installed and configured, it makes defining and adding new test scenarios very easy.

##Sample template##
A sample test setup is available [here](https://github.com/stanislawbartkowski/boatester/tree/master/NZPDATester). Can be copied and used as a starting point or template.

##General structure##

nzsqlcase.py  Customizable Boa tester starter
runtest.sh  Command line for nzsqlcase.py
  * resource  Directory containing all test case scenarios and dependencies.<br>
    commonprop.cfg  Common property file having global definitions<br>
    nzsqlrun.sh  Wrapper for nzsql command line tool<br>
    * test Contains all test scenarios<br>
      * Test1 Test scenario number 1, contains all properties and artifacts related to a single test<br> 
        test.properties Properties for a specific test scenario<br>
        nztest.scen Specification of test scenario steps and verification points<br>
        ... all other dependencies and test artifacts<br>
        * out Directory containing all expected test output, all files should have .txt extensions<br>
          lst1.txt<br>
          lst2.txt<br>
          ....<br>
      * Test2<br>
       test.properties<br>
       nztest.scen<br>
         * out<br>
            lst1.txt<br>
            ....<br>
      * Test3<br>
      ....<br>

##More detailed description of test elements##

###[runtest.sh](https://github.com/stanislawbartkowski/boatester/blob/master/NZPDATester/runtest.sh)###
Command line test starter. Launches Python nzsqlcase.py module.
###[nzsqlcase.py](https://github.com/stanislawbartkowski/boatester/blob/master/NZPDATester/nzsqlcase.py)###
Python test weaver. Contains common configuration parameters, can be customized accoring to needs.
###[resource/commonprop.cfg](https://github.com/stanislawbartkowski/boatester/blob/master/NZPDATester/resource/commonprop.cfg)###
Contains properties shared by all test. The only required definition is **nzsql** property, launcher for nzsql script. The property file can be extended according to needs.
###[resource/nzsqlrun.sh](https://github.com/stanislawbartkowski/boatester/blob/master/NZPDATester/resource/nzsqlrun.sh)###
Defined by **nzsql** property in commonprop.cfg file. The nzsql launcher should contain all necessary environment variables to execute nzsql scripts and statements without providing any additional parameters. But it is possible to define additional parameters specific for a particular test, for instance, different credentials, in the file nztest.scen, test scenario step sequence.

###resource/Test1###
  [test.properties](https://github.com/stanislawbartkowski/boatester/blob/master/NZPDATester/resource/test/Test1/test.properties)

At least two properties are required. Any other are test specific.
* descr : Test description
* nztest=nztest : Marker for PDA Netezza test case.


##[nztest.scen](https://github.com/stanislawbartkowski/boatester/blob/master/NZPDATester/resource/test/Test1/nztest.scen)##
Test scenario steps are defined in **nztest.scen**. Every line describes a single test executed stating from the top. Empty lines are ignored, # at the beginning is a comment line. 
The single line contains at most three columns separated by | character. A line can contain less than three columns, the missing columns accept an empty value.
The **nztest.scen** file can contain property substitution, placeholder %(parameter key)s. During execution the placeholder is replaced by a property from commonprop.cfg file, test specific test.properties file or environment variable.

Format:

command: SQL statement or script name | output file name | verify | additional command line parameters
 
### command
Command to be executed. Command shout be completed by the colon (:). The following commands are implemented:
* **nzscript:**
* sql:
* nzpathscript:
* runpathsh:
* runsh:
* verify

### SQL statement or script name
Depending on the command, SQL statement body, bash or nzsql script name, relative or absolute path.

### output file name
If not empty, an identifier of the output stream caught during execution. Test harness automatically adds .txt extension. The output file is later matched with the reference output file prepared beforehand.

### verify
Should be empty or contain **verify** word. If not empty test framework verifies the execution two ways:
* The nzsql or bash scripts exit with 0 exit code
* If **output file name** column is not empty compares current output against reference output in **out** directory.
If any of the checks fails the test is stopped as failed.

### additional command line parameters
If not empty, additional command line parameters for nzsql utility or bash script specified in **Sql or script name** column.

### Example of nztest.scn

........<br>
| sql: | SELECT * FROM _v_users | lst1 | verify<br>
| sql: |<br>
<br>
..........
<br>
resource<br>
   * test<br>
     * Test1<br>
        * out<br>
          * lst1.txt<br>

The output of **SELECT** statement is compared against **lst1.txt**. If both files do not match, then test is stopped as failed.






