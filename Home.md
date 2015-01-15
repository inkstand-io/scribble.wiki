#Overview

##Test Rules
Scribble provides a set of technology specific test rules that were initially written for testing inkstand components. But these test rules can be used in other projects that use the specific technologies, too. At the moment the following technologies are supported: 
* Java Content Repository (JCR, JSR 170, JSR283) 
* Lightweight Directory Access Protocol (LDAP) 
* Folders and Files 

###Test Rules and Rule Chain, JUnit way
To create a test rule, JUnit test rules may be instantiated directly: 

    @Rule
    TemporaryFolder folder = new TemporaryFolder();
 
If you need a chain of rules, that are nested, JUnit provides the RuleChain: 
    @Rule
    TestRule chain = RuleChain.outerRouler(new OuterRule()).around(new InnerRule());
 
This approach is perfectly alright but may become a bit awkward when you have multiple rules in the chain, that depend on each other. In that case you have to instantiate the rules before creating the chain: 

    OuterRule outer = new OuterRule();
    InnerRule inner = new InnerRule(outer); //inner depends on outer
    @Rule
    TestRule chain = RuleChain.outerRouler(outer).around(inner);
 
###Test Rule Chains, Scribble way
Scribble provides a set of rules that have dependencies on other rules. But the rules may be created using a builder pattern that allows the creation and configuration of interdependent rule in single line statements, that make the test setup more readable. The dependency mechanism is provided in the BaseRule on which all the Scribble rules depend on. Further, the Scribble utility class provides factory methods for creating specific rule builders.
Examples: 

Creating a temporary file with content from a classpath resource in a temporary folder:

Rule for a file with content 

    @Rule
    TemporaryFile file = Scribble.newTempFolder().aroundTempFile("example.txt").withContent().fromClasspathResource("/test/example.txt").build();

Rule for an empty file 

    @Rule
    TemporaryFile file = Scribble.newTempFolder().aroundTempFile("example.txt").build();

Creating an in memory JCR content repository 

    @Rule
    InMemoryContentRepository jcr = Scribble.newTempFolder().aroundInMemoryContentRepository().build();

Creating an active JCR Session 

    @Rule
    ActiveSession jcrSession = Scribble.newTempFolder().aroundInMemoryContentRepository().aroundSession().build();

Creating an content repository with initialized content. 

    @Rule
    ContentLoader content = Scribble.newTempFolder().aroundInMemoryContentRepository().aroundPreparedContent().fromUrl(someUrl).build();

