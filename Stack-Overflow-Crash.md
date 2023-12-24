> Stack Overflow Crash | EXCEPTION_STACK_OVERFLOW
> Usually caused by recursive Leveled Lists. Your Bashed Patch is most likely to be the source of this crash message, since it’s used to merge NPC & Item Leveled Lists (LLs).

> Solution: Disable your Bashed Patch. If crashing stops, you should try rebuilding the patch or create a Merged Patch in FO4Edit as it also covers Leveled Lists. If disabling or rebuilding the Bashed Patch doesn’t help, this crash was likely caused by another mod with broken LLs.
> In that case, run FO4Edit with your complete load order, select all plugins (CTRL + A), right click and Check For Circular Leveled Lists. After it completes the check, switch to the Messages tab on the right and see if there's any output. If nothing is shown, all of your mods are fine.
> One of the mods that can cause this crash is [Better Locational Damage - Leveled Lists](https://www.nexusmods.com/fallout4/mods/3815?tab=files). Other mods and plugins that extensively modify Leveled Lists are much more likely to cause it as well.
> Be careful when adding mods that extensively make changes to Leveled Lists mid-save, since sudden and heavy changes to LLs during an ongoing game could potentially cause this crash.
> Some early reports suggest the Reference Cap / Limit being at fault here. Run [this script](https://gist.github.com/aers/953a50c61b3028bce7e5376e8590abed) in FO4Edit with your full load order to check the reference count. If total reference count exceeds 2.1 million (2^21), start disabling mods with most references until you fall below this limit.
> If all else fails, find the suspect through a binary search method, mentioned on the fourth page.

Source: https://docs.google.com/document/d/17FzeIMJ256xE85XdjoPvv_Zi3C5uHeSTQh6wOZugs4c
