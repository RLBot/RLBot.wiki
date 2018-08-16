The RLBot framework has a presence in several package repositories, e.g. [PyPI](https://pypi.org/project/rlbot/) for python, jcenter for Java, and NuGet for .NET. Publishing to these repositories helps create a seamless experience for bot makers.

## Publishing Python to PyPI

This is the most important one, because it affects all bot makers regardless of their language of choice. This includes changes to the dlls, the GUI, and all python framework code. When you push a change to PyPI, everybody will get it ***automatically*** the next time they run one of their .bat files, so it's important that your changes not break any bot code or config files that were previously working.

Publishing PyPI is done with the `publishToPyPI` gradle task.

### First time setup

1. First, set up the prerequisites for running gradle:
   1. Make sure you've installed the Java 8 JDK or newer. Here's the [Java 10 JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk10-downloads-4416644.html).
   1. Make sure you've [set the JAVA_HOME environment variable](https://javatutorial.net/set-java-home-windows-10).
2. Next, create a .pypirc file in your home directory. You'll need the password. See the sample file below. You can also read [the documentation](https://docs.python.org/3.6/distutils/packageindex.html#pypirc).

```
[distutils]
index-servers =
  pypi
  pypitest

[pypi]
username=RLBotOfficial
password=****

[pypitest]
repository=https://test.pypi.org/legacy/
username=RLBotOfficial
password=****
```

### Preparing the metadata

Metadata for the package is specified in https://github.com/RLBot/RLBot/blob/master/src/main/python/setup.py. Most importantly, you need to increment the version number. It should be one higher than the version shown at https://pypi.org/project/rlbot/.

### Testing the update

You can skip this step if you're confident.

1. Open a terminal in the root directory and run `gradlew.bat publishToTestPyPI`.
1. Verify that the new version appeared at https://test.pypi.org/project/rlbot/
1. Run `pip uninstall rlbot` and then  `pip install --index-url https://test.pypi.org/simple/ rlbot`
1. Verify that this version of rlbot works using a dummy project.

### Pushing the update

Open a terminal in the root directory and run `gradlew.bat publishToPyPI`.
