# Preface

Vanilla chunk system itself is enough complicated. First, it involves concurrency, bringing concurrent 
programming into some parts, which never needed this before. Second, it's a complex system, so many feel hard to analyze 
and eventually, end up with "if the code runs, don't touch it".

This article aims to help you solve the latter problem, and help you notice the first one. So, you may not run into the 
next problem, or if you run into a problem, you may have a clue about what actually happened.

## Notes

This article is based on Minecraft 1.21.11, applicable to both NeoForge and Fabric. Some part of the chunk system is 
refactored within 1.21 and the differences are noted in the content.

Moonrise (Paper and its downstream) is also a rewritten chunk system implementation. 
It's some different from this and some content in this article may not apply.

Details before 1.21 is variously different from a bit to a lot and the content in this article may not apply. 
However, I may note some detail that is different from 1.20 based on what I've known. Not all of them.

Some hints: 
1. Learn basic Object-Oriented Programming.
2. Practice good coding and game modding skill.
3. If you want to be completely clear about what's going on and why, consider learning concurrent programming. 
   You may need basic CS knowledge in order to achieve that.
