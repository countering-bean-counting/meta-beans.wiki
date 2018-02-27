Key difference from Influence - focus on HOW MUCH

# Areas of Focus 

## Interest

### Views
* WatchEvents (stars) - How many people are looking at my code?
* Traffic (permissions limitations) - How many people are looking at my code?

### Clones

### Forks

### Blogs

## Consuming

### Downloads

### Depends-on

### Re-use (Ancestry)

## How is open source participation currently being measured?

## Community Metrics

### OpenStack
* https://www.openstack.org/analytics
* http://activity.openstack.org/dash/browser/
* http://activity.openstack.org/dash/reports/2015-q3/pdf/2015-q3_OpenStack_report.pdf
* https://speakerdeck.com/jgbarah/the-quantitative-state-of-the-open-cloud-2015-edition
* "Capabilities for open source technology innovation: a study of collaboration characteristics across OpenStack project participants", Allison Randal, not published, will provide link once available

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

## Github Research

### Influence analysis of Github repositories
* https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4975729/
* Avelino G, Valente MT, Hora A. What is the truck factor of popular Github applications? A first assessment. PeerJ Prepr. 2015;3:e1233. doi: 10.7717/peerj.1233. [Cross Ref]
* Casalnuovo C, Vasilescu B, Devanbu PT, Filkov V (2015) Developer onboarding in Github: the role of prior social links and language experience. In: Proceedings of the 2015 10th joint meeting on foundations of software engineering, ESEC/FSE 2015, Bergamo, Italy, August 30–September 4, 2015
* Cosentino V, Izquierdo JLC, Cabot J (2014) Three metrics to explore the openness of Github projects. CoRR. arXiv:1409.4253
* Hauff C, Gousios G (2015) Matching Github developer profiles to job advertisements. In: 12th IEEE/ACM working conference on mining software repositories, MSR 2015, Florence, Italy, May 16–17, 2015, pp 362–366
* Jurado F, Marín PR. Sentiment analysis in monitoring software development processes: an exploratory case study on Github’s project issues. J Syst Softw. 2015;104:82–89. doi: 10.1016/j.jss.2015.02.055. [Cross Ref]
* Kaplan DT. Google’s pagerank and beyond: the science of search engine rankings by Amy N. Langville; Carl D. Meyer. Am Math Mon. 2008;115:765–768.
* Kleinberg JM. Authoritative sources in a hyperlinked environment. J ACM. 1999;46:604–632. doi: 10.1145/324133.324140. [Cross Ref]
* Lima A, Rossi L, Musolesi M (2014) Coding together at scale: Github as a collaborative social network. CoRR. arXiv:1407.2535
* Loyola P, Ko IY (2014) Population dynamics in open source communities: an ecological approach applied to Github. In: 23rd international world wide web conference, WWW ’14, Seoul, Republic of Korea, April 7–11, 2014, companion volume, pp 993–998
* McDonald N, Blincoe K, Petakovic E, Goggins SP. Modeling distributed collaboration on Github. Adv Complex Syst. 2014;17:7–8. doi: 10.1142/S0219525914500246. [Cross Ref]
* Ray B, Posnett D, Filkov V, Devanbu PT (2014) A large scale study of programming languages and code quality in Github. In: Proceedings of the 22nd ACM SIGSOFT international symposium on foundations of software engineering, (FSE-22), Hong Kong, China, November 16–22, 2014, pp 155–165
* Tsay J, Dabbish L, Herbsleb JD (2014) Influence of social and technical factors for evaluating contribution in Github. In: 36th international conference on software engineering, ICSE ’14, Hyderabad, India, May 31–June 07, 2014, pp 356–366
* Vasilescu B, Posnett D, Ray B, van den Brand MGJ, Serebrenik A, Devanbu PT, Filkov V (2015a) Gender and tenure diversity in Github teams. In: Proceedings of the 33rd annual ACM conference on human factors in computing systems, CHI 2015, Seoul, Republic of Korea, April 18–23, 2015, pp 3789–3798
* Vasilescu B, Serebrenik A, Filkov V (2015b) A data set for social diversity studies of Github teams. In: 12th IEEE/ACM working conference on mining software repositories, MSR 2015, Florence, Italy, May 16–17, 2015, pp 514–517
* Xavier J, Macedo A, Maia MA (2014) Understanding the popularity of reporters and assignees in the Github. In: The 26th international conference on software engineering and knowledge engineering, Hyatt Regency, Vancouver, BC, Canada, July 1–3, 2013, pp 484–489
* Yu Y, Yin G, Wang HM, Wang T (2014) Exploring the patterns of social behavior in Github. In: Proceedings of the 1st international workshop on crowd-based software development methods and technologies, CrowdSoft 2014, Hong Kong, China, November 17, 2014, pp 31–36
* Yu Y, Wang HM, Filkov V, Devanbu PT, Vasilescu B (2015) Wait for it: determinants of pull request evaluation latency on Github. In: 12th IEEE/ACM working conference on mining software repositories, MSR 2015, Florence, Italy, May 16–17, 2015, pp 367–371
* Search for arxiv articles about Github: http://arxiv.org:443/find/all/1/ti:+github/0/1/0/all/0/1
* Coding Together at Scale: GitHub as a Collaborative Social Network
  * https://arxiv.org/abs/1407.2535
