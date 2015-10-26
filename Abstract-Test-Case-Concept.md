The Abstract Test Case provides the framework for conformance test cases. Conformance test cases interact with the System under Test (SuT) and are designed to test the reaction of the SuT to a sequence of requests and responses sent by the conformance test case.

The following file contains the java code of the Abstract Test Case. All conformance test cases will be derived from this class.

[Abstract Test Case](https://github.com/MSG134/LoggingTests/blob/master/TC/src/main/java/de/fraunhofer/iosb/tc/AbstractTestCase.java)

The three phases of the test case are clearly shown: the preamble, test-body and post-amble.
The preamble contains the requests and responses to bring the SuT into a state in which the test purpose can be tested. The test-body is the code which performs the requests and responses to test the test purpose. The post-amble conatins the requests and responses to return the SuT into a given state. The verdicts that are available in each state are limited by the throw statements:

    protected abstract void performTest(IVCT_RTI ivct_rti, TcParam tcParam) throws TcInconclusive, TcFailed;


    protected abstract void preambleAction(IVCT_RTI ivct_rti, TcParam tcParam) throws TcInconclusive;


    protected abstract void postambleAction(IVCT_RTI ivct_rti, TcParam tcParam) throws TcInconclusive;
