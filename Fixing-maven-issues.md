## Issue 1: ### at org.codehaus.plexus.archiver.AbstractArchiver$1.hasNext(AbstractArchiver.java:467)


Updating maven assembly plugin to latest version fixed my problem.

`<artifactId>maven-assembly-plugin</artifactId>`
                `<version>2.6</version>`

Note:- You need to provide the maven version explicitly.