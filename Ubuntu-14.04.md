# Stuff I needed to do to run a Gradle build on Ubuntu 14.04

```bash
sudo apt-get install libbcprov-java
sudo cp /usr/share/java/bcprov-1.49.jar /usr/lib/jvm/java-7-openjdk-amd64/jre/lib/ext/
```

Edit `/etc/java-7-openjdk/security/java.security` to have the following line: 

```
security.provider.1=org.bouncycastle.jce.provider.BouncyCastleProvider
```

and renumber all the other security.provider lines, bumping 1 to 2, 2 to 3, etc.
