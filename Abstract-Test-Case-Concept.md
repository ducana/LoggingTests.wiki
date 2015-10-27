The Abstract Test Case provides the framework for conformance test cases. Conformance test cases interact with the System under Test (SuT) and are designed to test the reaction of the SuT to a sequence of requests and responses sent by the conformance test case.

The following file contains the java code of the Abstract Test Case. All conformance test cases will be derived from this class:

[Abstract Test Case](https://github.com/MSG134/LoggingTests/blob/master/TC/src/main/java/de/fraunhofer/iosb/tc/AbstractTestCase.java)

The three phases of the test case are clearly shown: the preamble, test-body and post-amble.
The preambleAction (preamble) contains the requests and responses to bring the SuT into a state in which the test purpose can be tested. The performTest (test-body) is the code which performs the requests and responses to test the test purpose. The postambleAction (post-amble) contains the requests and responses to return the SuT into a given state. The verdicts that are available in each state are limited by the throw statements:

    protected abstract void preambleAction(IVCT_RTI ivct_rti, TcParam tcParam) throws TcInconclusive;
    protected abstract void performTest(IVCT_RTI ivct_rti, TcParam tcParam) throws TcInconclusive, TcFailed;
    protected abstract void postambleAction(IVCT_RTI ivct_rti, TcParam tcParam) throws TcInconclusive;

A test case writer will decide which services are required to perform the test and distribute these services to the three methods according to which phase the services belong.

The interface to the RTI is wrapped by the IVCT_RTI class to provide all the standard HLA calls as well as sensible combinations of services to make test cases easier to write and maintain. The interface to the federate ambassador has also been wrapped. These wrappers provide access points to do logging, store data, filtering, automatic responses for certain events and test whether a test case has received an abort test case message.


Several other components are required to run a test case:

* Test Case Parameters (TcParam.java) - SuT and HLA parameters which tailor the test case to the SuT. These can include federate names, UUIDs, object class names, interaction class names etc.

* Local Cache (LocalCache.java) - a class which holds all the data and states of the HLA application in a compact way. It is more than just a data cache it has a pointer to the IVCT_RTI and it may be programmed to automatically respond to various HLA services. By use of semaphores, the synchronisation of the test case calls can be achieved. This class is a critical component of the test suite and knows how to evaluate details of the test suite.

* Federate Ambassador (IVCT_FederateAmbassador.java) - a class to receive and store calls from the RTI.


The above components interact in the following manner:

Test case parameters should be read from a SuT specific configuration file and are used by the test case to configure the RTI and test case calls.

The local cache is used by the test case and the federate ambassador to capture the application data of the HLA services.

Federate ambassador receives calls from the RTI and then calls the local cache with the service data of the call. The Federate ambassador should be kept simple - any complexities should be handled in the data cache.


Whenever a test case is terminated, a verdict shall be supplied to the caller of the test case. The verdict and test phase are recorded in a test report and a log file.
