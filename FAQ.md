# FAQ {#faq}
[TOC]
 
# Will there be an API like this for Starcraft II? {#faq-sc2}
 
  The BWAPI team is not interested in developing an API for [Starcraft II](http://www.battle.net/sc2/). Some reasons are listed below.
  - [Blizzard Entertainment](http://www.blizzard.com) has a strict anti-hacking policy for its newer games.
  - Creating hacks and freely moving about the binary is far more difficult than doing so with [Starcraft: Broodwar](http://www.blizzard.com/games/sc/).
  - It will be difficult to maintain because of frequent updates.
  - The [Starcraft II](http://www.battle.net/sc2/) engine is not ideal for AI development. We can increase the logical frame rate of Broodwar easily, so that games can be played more quickly, allowing some AIs to learn more quickly.
  - AI/API developers will need to handle far more information than with BWAPI.
  - Embarking on such a project will require an exponentially greater amount of time to develop.
  - The [system requirements](http://www.blizzard.com/support/article.xml?tag=SC2MINSPEC) are in another universe compared to those of [Starcraft: Broodwar](http://www.blizzard.com/support/article.xml?articleId=25801).

# When are units deleted? When do Unit pointers become invalid? {#faq-units-invalid}
 
  Units are deleted only after the match ends.
 
# Should I Make an AI DLL Module or an AI Client Program? {#faq-dll-or-client}
  It is completely up to you. Each type has advantages and disadvantages. If you are a beginner, the DLL module is recommended.

## DLL Module {#faq-dll}
  * Low overhead
  * Most functional
  * Must compile with Visual C++

## Client Program {#faq-client}
  * Can use any compiler
  * Prevents potential cheating (unable to read memory from another process)

# Why use Visual Studio? {#faq-visual-studio}
  The BWAPI uses Visual C++ for its friendly interface and powerful debugger. Users that are new to BWAPI or C++ can simply download the Integrated Developer 
  Environment (IDE), install BWAPI, open the project, and click "Build". It is very easy to use and the only drawback is that it is not up-to-date with the 
  new C++ language standard.

# Can I use another compiler? {#faq-compiler}
  You can only use another compiler for a Client AI. Compiling AI DLL Modules to be loaded by BWAPI directly, or even BWAPI itself can only result in 
  incompatibilities with modules compiled in Visual C++. This is because maybe elements of the C++ standard are *implementation defined*, including structure of stl containers and implementation of virtual functions.

# Is the API thread-safe? {#faq-thread-safety}
  No. The API is not thread safe. Adding thread-safety to the API will only add unnecessary overhead. If you want your bot to use the API in a 
  multi-threaded environment, you will have to put locks on copies of the data retrieved during the onFrame callback.

# What is a Force? {#faq-force}
  A Force is another name for Team. In fact, the term "Team" is never used by Starcraft's Campaign Editor "StarEdit". 
  Default team names are also called "Force #" by Starcraft. In addition, players in the same Force are not necessarily allies, and thus not
  part of the same team.

![In-game forces](forces.gif)

# Where is Heal Move? {#faq-heal-move}

You can HealMove by using either of the following calls;
~~~{.cpp}
pUnit->attack(position);
pUnit->useTech(TechTypes::Healing, position);
~~~

