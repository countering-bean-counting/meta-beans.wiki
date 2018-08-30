## How is open source participation currently being measured?

### OpenStack
* https://www.openstack.org/analytics
* http://activity.openstack.org/dash/browser/
* http://activity.openstack.org/dash/reports/2015-q3/pdf/2015-q3_OpenStack_report.pdf
* https://speakerdeck.com/jgbarah/the-quantitative-state-of-the-open-cloud-2015-edition
* "Capabilities for open source technology innovation: a study of collaboration characteristics across OpenStack project participants", Allison Randal, not published, will provide link once available
* Gender Diversity Analysis in the OpenStack Community (Bitergia + Intel) - http://superuser.openstack.org/wp-content/uploads/2017/12/Gender-Diversity-Analysis-in-the-OpenStack-Community-2017-S2.pdf
  * Technical contributions - git + gerrit
    * source code contributions
    * code review contributions
    * highest rank in gender diversity - by number of female contributors, and their respective activity.
  * Non-technical contributions - mailing lists
  * "Attendee" information - Openstack Foundation records (not public)
  * How was gender designated for people in the Leadership/Governance section?
    * Likely used bio and profile information on the linked webpages - eg, https://www.openstack.org/foundation/board-of-directors/
    * via mtreinish: "...they probably used the foundation membership. Gender was a field in the metadata there" 
  * This statement is uninformed. They should consider economic and employment trends.
    * "...overall decrease of total OpenStack contributors. The same is true when examining the level of
activity. These trends may indicate the overall maturation of the OpenStack project itself."
    * In 2016, there were mass layoffs from companies that had employed upstream Openstack contributors such as Hewlett-Packard Enterpries (HPE) and Intel shut down the OSIC (Open Stack Innovation Center)
  * The contributor distribution plots show a higher proportion of UNIDENTIFIED gender contributors than women. 
  * Nova is listed in the top 10 for having female authors. That doesn't sound right to me. Also the ratios don't make sense, unless they are percentages without the %.
    * Num authors:97 num commits:766 authors (women/total) 16.19 commits: (women/total) 7.43
    * Doesn't list the portion of unidentified
    * Given the high proportion of unidentified, leaderboard is inappropriate
    * Should consider gender of CORE contributors (weight somehow)
    * The proportion of female commits in Nova seems high -- doesn't show the distribution of the commits among the identified women (eg, were all of them by like 1 or 2 women?)
  * Number of commits by gender over time + Number of developers by gender authoring those commits over time
    * unidentified gender is higher than female
    * Totals don't tells us much, plot makes it hard to really see rate of change.
    * needs to error check against unidentified (does proportion of unid'ed go up when prop of women goes down?)
    * Needs a sample check of unidentified - take a sample and either survey or try to identify them manually, what proportion of the sample are female and what could this suggest about the unidentified?
    * also instead of full proportion, given unidentified, I'd just take samples and predict proportions based on samples
    * alternatives
      * distribution of commits (how many by same women)
      * retention - how many continued to commit in the 4 years
      * proportion of women rate of change over time (increase/decrease) 
 
### Meego 
* https://web.archive.org/web/20130529020832/http://wiki.meego.com/Metrics/Dashboard
* Metrics proposed:
  * Drupal members
  * Bugzilla (bugs opened, bugs closed, active users)
  * Mailing lists (members, posts, threads)
  * gitorious (commits, employer details for committers) - should use Jon Corbet's scripts like are used in the LF yearly kernel data.
  * Wiki (edits, new pages)
  * Forums (members, posts)
  * IRC (total comments, people on channel)
  * Transifex (Languages, translators, strings translated)
  * Community OBS (uploads, users)
  * SDK downloads (potentially extrapolated from meego.com)
  * Metrics/Mailing list queries: SQL queries against the MLStats database
  * Metrics/MediaWiki queries: SQL queries against a MediaWiki database
  * Metrics/IRC queries: SQL queries against the superseriousstats database
  * Metrics/Forum queries: SQL queries against the forum database
  * Metrics/Bugzilla queries: SQL queries against the Bugzilla database
* Examples 
  * 439,963 unique people visited this month (430,070 last month).
  * 1,796,288 pageviews (1,857,907 last month); 599,573 total visits (597,658 last month)
  * 25,801 people are members of MeeGo.com (was 24,019 last month)
  * Dev ML subscribers = 4772; Community = 3736; iL10N = 2607; SDK = 3197
  * Mailing Lists: 5890 posts this month; 200 people posted 2+ msgs
  * Forums: 2255 posts. 242 people posted 2+ messages
  * New Bugs Created: 1938; Bugs Resolved: 2871
  * Downloads: 52,627 1.2 Netbook, 626 1.2 IVI, 1505 1.1 N900, 3072 Tablet
  * Active Users: Estimated at 800 – 1000 people.
  * Mailing Lists: 302 people with unique email addresses posted (308 last month)
  * Forums: 412 people posted at least one item (262 last month)
  * Bugzilla: 773 people performed some action (624 last month)
  * Wiki: 276 edited the wiki (205 last month)
  * IRC: 410-520 people logged into #meego simultaneously most days

### Mozilla Participation Metrics project 
* https://wiki.mozilla.org/ParticipationSystems/Participation_Metrics
* Right now we don’t have the information we need -- across Mozilla -- to make informed decisions or gauge our performance on participation of core contributors.
* Contribution metrics -- clear measures of activity/contribution from available data sources
  * looks at counts of things, basic dashboard, naive metrics
* Community sentiment -- clear understanding of the sentiment, health and interest areas of our communities and Mozillians
  * Net Promoter Survey - http://feedbacklabs.org/blog/net-promoter-score-for-the-nonprofit-sector-what-weve-learned-so-far/
* See also - https://wiki.mozilla.org/ParticipationSystems/CommunityAnalytics

### Xen
* http://projects.bitergia.com/xen-project-dashboard/browser/

### Puppet community metrics
* https://events.linuxfoundation.org/images/stories/pdf/lceu2012_foster.pdf
* things to measure:
  * Measure progress in your community over time
  * Who contributes
  * Where are people contributing
  * Spot trends
  * Gauge interest
  * Learn more about key contributors
  * Recognize contributions
 * Examples (Puppet)
   * 4864 members & 1249 messages in Puppet-Users
   * 899 members and 157 messages in Puppet-Dev
   * 916 nicks on #puppet IRC channel
   * 1731 Puppet Forge users & 577 modules
   * 3526 Redmine accounts
   * 399 forks / 1014 watchers of Puppet
   * 6 month comparison of ^^
  * Bugs:
    * who is filing
    * who is resolving
    * correlation to releases
    * who is participating in other ways (tagging/triage)

### Symphony
 * http://blog.symphony.foundation/2016-by-the-numbers
 * Metrics in report:
   * Hosted project count by state of repo (# of projects in a given state, archived, active, etc)
   * commits per week per org over time (to show velocity)
   * size of working group standards document (admitted it's a crude measure) over time (to show "participation")
     * individual vs total working group activity (this goes up over time while individual trends down)
   * contributor location (also admitted to be rough)

### R community
* consensus via commits - https://www.r-bloggers.com/the-social-dynamics-of-the-r-core-team/

## Non-project-specific Open Source Community Metrics

### Overview of data extraction tools/methods for Open Source
* http://fastwonderblog.com/2016/01/30/extracting-data-from-open-source-communities/
* Many of the tools linked have not been updated in YEARS
* Many are just simple scripts that depend on having a lot of local infrastructure set up
* Metrics Grimoire - https://metricsgrimoire.github.io
  * Set of pretty basic python scripts that interface with different data sources
* Source code repo log extraction - https://metricsgrimoire.github.io/CVSAnalY/
  * breaks up commit messages and throws them into a database
  * could be useful as a guide for unfamiliar version control tools
* Community Network visualization - http://gource.io/
  * looks pretty interesting, author has another blog post on this linked below.
* Mailing List Analytics - https://metricsgrimoire.github.io/MailingListStats/
  * breaks up fields and throws it into a database
  * "analysis" is sql queries you write from what i can tell
* Bugs (bicho) - https://github.com/MetricsGrimoire/Bicho
  * breaks up fields and throws it into a database
  * possible reference for seeing api's for different bug trackers

### Visualization for FLOSS community analysis
* http://fastwonderblog.com/2015/08/04/network-analysis-and-community-visualizations/

### Grimoire Labs - Software Development Analytics 
* https://grimoirelab.github.io/
* Looks like Bitergia folks
* More about infrastructure and data pipeline from peeking at the projects
* depends on local installs of mysql, redis, elasticsearch
* Not well documented, also seems really rough around the edges
* All in python, seems like R could be a good alternative
* Training manual: https://www.gitbook.com/book/jgbarah/grimoirelab-training/details

### "Top 5 OS Community Metrics"
* https://opensource.com/business/15/12/top-5-open-source-community-metrics-track
* activity of the community and how it evolves over time
  * how much the community is doing
  * number of commits gives a first idea about the volume of the development effort
  * number of tickets opened provides insight into how many bugs are reported or new features are proposed
  * number of messages in mailing lists or posts in forums gives an idea of how much discussion is being held in public
* size - number of people participating
  * how many people did a sizable chunk of the activity
* performance - how people + processes are performing
  * how long processes take to finish
  * time to resolve tickets
  * Time spent in code review—from the moment when a change to the code is proposed to the moment it is accepted
    * how long to get proposed to change up to quality?
  * how well the project is coping with pending work, such as the ratio of new to closed tickets, or the backlog of still non-completed code reviews
    * are resources put into projects enough?
* demographics
  * age (time since members joined the community)
* diversity - who is doing how much
  * pony/elephant factor (who is doing majority of work or is it distributed?)
    * https://ke4qqq.wordpress.com/2015/02/08/pony-factor-math/

### Age/Turnover
* https://www.oreilly.com/ideas/measure-your-open-source-communitys-age-to-keep-it-healthy
* community aging chart
