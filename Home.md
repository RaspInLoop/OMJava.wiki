# Prepare a Release build.

## Windows:
On a fresh pull of code (without any local modification)

`set OPENMODELICAHOME=C:\OpenModelica1.12.0-64bit`  only if you want to run unittests

`mvn release:prepare -DpushChanges=false -Darguments="-DskipTests -Dgpg.skip" -DskipTests -Dresume=false`

then answer to the following question

_What is the release version for "OMJava"? (org.raspinloop.openmodelica:OMJava) 0.0.2: :_

_What is SCM release tag or label for "OMJava"? (org.raspinloop.openmodelica:OMJava) OMJava-0.0.2: **0.0.2**:_

_What is the new development version for "OMJava"? (org.raspinloop.openmodelica:OMJava) 0.0.3-SNAPSHOT: :_