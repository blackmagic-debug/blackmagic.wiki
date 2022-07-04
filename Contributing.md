# WARNING: The content of this wiki has been moved to http://black-magic.org website. Please update your links.
We still welcome and encourage contributions to the Black Magic Probe documentation through the [website repository](https://github.com/blackmagic-debug/black-magic-org).
---

## General
* Join the [Discord channel](https://discord.gg/P7FYThy)
* Join the [mailing list](http://sourceforge.net/p/blackmagicdebug/mailman/)
* Edit this wiki
* Use [Linux kernel coding style](https://www.kernel.org/doc/html/latest/process/coding-style.html)
* Submit changes with [Github pull-requests](https://guides.github.com/introduction/flow/)

## Patch Policy (draft)
 - @gsmcmullin and @esden are general maintainers.  We have push rights and will merge approved patches.
 - Any patch that fails to build in CI may be ignored.
 - Because we can't test all possible hardware platforms, we will need target specific maintainers to test and approve non-trivial changes to target support code.
 - Trivial patches such as adding a device ID to a switch statement may be merged without approval.
 - All existing code may be assumed to be maintained by @gsmcmullin or @esden, as patches appear that we can't test we will ask for a volunteer maintainer on Discord or approach someone directly based on git history of the code in question.
 - Patches for new targets that don't affect existing targets will be merged
without further testing assuming they conform to style and don't do anything stupid.  The author becomes the maintainer for that target.
 - If the code is orphaned and no maintainer can be found in reasonable time, the patch author may take over as the new maintainer.
 - The current maintainer should be noted in the copyright banner at the top of the file in question.
 - The Github request review feature of pull requests should be used to request a review from the maintainer.

## Wiki pages with specific dev info
- [[Hacking]]
- [[Adding target drivers]]
- [[Tips for Cortex M Target Implementors]]
