# Most frequent problems and their solutions


## Import errors:
If you run into an import error that works fine when testing outside of rlbot but crashes when loading your agent, it can most often be solved by simply moving the import statement to your agent's init method. This is helpful for libraries such as tensorflow and rlutilities

## "I hit play and nothing happens"
Make sure you allow the rlbot framework to open rocket league for you. Rocket league has to be launched with special flags to allow our framework access.

