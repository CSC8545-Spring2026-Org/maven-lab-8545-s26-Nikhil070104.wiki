Questions.
1.How does Gradle differ from Apache Maven in terms of build configuration?
2.What is the role of the Gradle build lifecycle, and how does it compare to the Maven build lifecycle?
3.What are Gradle tasks, and how can custom tasks be created and executed?
4.What are the advantages of using Gradle in large-scale projects?
5.How does Gradle support incremental builds?

Gradle Beginner Tutorial
https://github.com/Nikhil070104/gradle-lab-8545-s26-Nikhil070104#
I completed the 6-part Gradle beginner tutorial. The initialization process was straightforward using gradle init. I learned how Gradle manages dependencies through version catalogs and how the build cache significantly speeds up builds.I had a few difficulties understanding how appying plugins worked and exploring incremental builds. Overall, Gradle seems more flexible than Maven but has a steeper learning curve initially.

Maven vs Gradle
Maven and Gradle are both popular build automation tools used mainly for Java projects, but they differ in how they work and how flexible they are. Maven uses an XML file called pom.xml where the build process is defined in a strict and structured way, making it easier for beginners to understand and follow. It follows a convention over configuration approach, meaning developers must stick to predefined rules, which makes it simple but less flexible. On the other hand, Gradle uses scripts written in Kotlin, which makes it more flexible and powerful because it allows developers to write custom logic. Gradle is generally faster than Maven because it supports incremental builds and caching, meaning it only rebuilds what has changed. While Maven is widely used and well-supported in IDEs like Eclipse and IntelliJ, Gradle is becoming more popular, especially for large-scale projects and Android development, due to its speed and flexibility.

