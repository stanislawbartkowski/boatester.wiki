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
  * resource  Directory containing all test case scenarios and dependencies.
    commonprop.cfg  Common property file having global definitions.
    nzsqlrun.sh  Wrapper for nzsql command line tool
    * test Contains all test scenarios
      * Test1 Test scenario number 1
        * out Directory containing all expected test output, all files should have .txt extensions.
          lst1.txt
          lst2.txt
          ....
        test.properties Properties for a specific test scenario.
        nztest.scen Specification of test scenario steps and verification points.
        ... all other dependencies and test artifacts
      * Test2


