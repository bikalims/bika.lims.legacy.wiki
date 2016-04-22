You are here: [Home](https://github.com/bikalabs/Bika-LIMS/wiki) · [Changelog](https://github.com/bikalabs/Bika-LIMS/wiki/changelog) · Bika LIMS 3.1.11
***

**Bika LIMS 3.1.11 (aka BL3111) is the new current stable release of Bika LIMS**. 

BL3111 is a bug-fixes release for 3.1.x series (Long Term Support). From this version onwards, new functionalities will be included in 3.2.x, while 3.1.x versions will only include fixes.

**Visit [Bika LIMS 3.1.11 package at pypi](https://pypi.python.org/pypi/bika.lims/3.1.11)**

***

###Before your upgrade

![](https://raw.githubusercontent.com/bikalabs/Bika-LIMS/3.1.9/bika/lims/browser/images/warning.png) If your version is prior to 3.1.9, read the ["Before your upgrade" from BL319 announcement](https://github.com/bikalabs/Bika-LIMS/wiki/Bika-LIMS-3.1.9#before-your-upgrade) first!.

![](https://raw.githubusercontent.com/bikalabs/Bika-LIMS/3.1.9/bika/lims/browser/images/warning.png) **Remember to [make a backup](http://docs.plone.org/manage/deploying/backup.html)**


###Upgrade instructions

There is no need for further changes or modifications elsewhere in the Bika LIMS instance. If your instance to be updated has been customized, please review whether the customizations are affected by the upgrade through the [CHANGELOG.txt file published with the release](https://raw.githubusercontent.com/bikalabs/Bika-LIMS/3.1.11/docs/CHANGELOG.txt).

See [Installing Bika LIMS](https://github.com/bikalabs/Bika-LIMS/blob/3.1.11/docs/INSTALL.rst) and/or [upgrading Bika LIMS](https://github.com/bikalabs/Bika-LIMS/blob/3.1.11/docs/INSTALL.rst)


###After your upgrade
- Use the [users](http://lists.sourceforge.net/lists/listinfo/bika-users), [designers](https://groups.google.com/forum/?hl=en) and [developers](http://lists.sourceforge.net/lists/listinfo/bika-developers) lists, IRC ([irc://freenode.net/#bika](http://webchat.freenode.net?randomnick=1&channels=%23bika&uio=d4)) or [Slack](http://slackin.bikalims.org) if you have any question or feedback (free support),
- Please help us spread the word about Bika LIMS! Maybe you can write about the project on your blog, website, talk about Bika LIMS at conferences, or let your friends and colleagues know this feature rich FOSS LIMS. With your help we can grow the community!    
- To improve Bika LIMS in your language consider [contributing to translations](https://www.transifex.com/projects/p/bika-lims/),
- Log issues, feature requests, or bugs in the [Issue Tracker](http://jira.bikalabs.com/),
- Enable your Bika LIMS instance to [report bugs to us automatically](https://github.com/bikalabs/bika.lims/blob/3.1.11/docs/INSTALL.rst#log-errors-to-sentrybikalabscom).
- Contact any of the [Certified Professional Bika Service Providers](http://www.bikalims.org/support-and-service-provision) with specific questions or to learn more about making the most of Bika LIMS.

***


### Tickets closed

- [LIMS-2225](https://jira.bikalabs.com/browse/LIMS-2225): Formatted results not displayed properly in Worksheet's transposed layout
- [LIMS-2001](https://jira.bikalabs.com/browse/LIMS-2001): Duplicate for one analysis only
- [LIMS-1809](https://jira.bikalabs.com/browse/LIMS-1809): Typos. Perdiod an missing spaces
- [LIMS-2221](https://jira.bikalabs.com/browse/LIMS-2221): Decimal mark doesn't work in Sci Notation
- [LIMS-2219](https://jira.bikalabs.com/browse/LIMS-2219): Using a SciNotation diferent from 'aE+b / aE-b' throws an error
- [LIMS-2220](https://jira.bikalabs.com/browse/LIMS-2220): Raw display of exponential notations in results manage views
- [LIMS-2216](https://jira.bikalabs.com/browse/LIMS-2216): Results below LDL are not displayed in reports
- [LIMS-2217](https://jira.bikalabs.com/browse/LIMS-2217): Specifications are not set in analyses on Analysis Request creation
- [LIMS-2218](https://jira.bikalabs.com/browse/LIMS-2218): Result is replaced by min or max specs when "<Min" or ">Max" fields are used
- [LIMS-2215](https://jira.bikalabs.com/browse/LIMS-2215): Decimal mark not working
- [LIMS-2203](https://jira.bikalabs.com/browse/LIMS-2203): 'Comma' as decimal mark doesnt work
- [LIMS-2212](https://jira.bikalabs.com/browse/LIMS-2212): Sampling round- Sampling round templates show all system analysis request templates
- [LIMS-2209](https://jira.bikalabs.com/browse/LIMS-2209): error in manage analyises
- [LIMS-1917](https://jira.bikalabs.com/browse/LIMS-1917): Inconsistencies related to significant digits in uncertainties
- [LIMS-2015](https://jira.bikalabs.com/browse/LIMS-2015): Column spacing on Client look-up
- [LIMS-1807](https://jira.bikalabs.com/browse/LIMS-1807): Validation for Start Date - End date relationship while creating invoices and price lists
- [LIMS-1991](https://jira.bikalabs.com/browse/LIMS-1991): Sort Order for Analysis Categories and Services
- [LIMS-1521](https://jira.bikalabs.com/browse/LIMS-1521): Date verified column for AR lists
- [LIMS-2194](https://jira.bikalabs.com/browse/LIMS-2194): Error when submitting a result
- [LIMS-2169](https://jira.bikalabs.com/browse/LIMS-2169): Cannot start instance
- [WINE-125](https://jira.bikalabs.com/browse/WINE-125): Client users receive unauthorized when viewing some published ARs