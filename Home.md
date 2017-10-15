# Introduction to Edraak Platform
This document should help you to get started with Open edX and the [Edraak fork of Open edX](github.com/Edraak/edraak-platform). Mainly it focuses as a pointer to the different documents that we have at Edraak, and to guide you when you need to make an open-source contribution to Open edX.

# What is Open edX
The Open edX platform is a free--and open source--course management system (CMS) that was originally developed by edX. The Open edX platform is used all over the world to host Massive Open Online Courses (MOOCs) as well as smaller classes and training modules.

Learn more at the [Open edX Portal](https://open.edx.org/about-open-edx).

## Open edX Releases
From now on, you'll hear a lot about edX versions. For a start you should try Ficus, or more precisely the `open-release/ficus.3` version. For more info please check this [page about the releases](https://openedx.atlassian.net/wiki/spaces/DOC/pages/11108700/Open+edX+Releases).

# What is the Edraak Platform?
The Edraak platform is a fork (i.e. same code with some customization) of the Open edX platform. This document provides an overview of those features with links to the available documents, although not comprehensive.

# I Want to Code!
Usually it's better to ask someone in the team to guide you through the process. However, assuming that you're alone, the Edraak Rampup Process should help you.

# What to Learn?
Learning Open edX may seem like a maze, this section is dedicated to make it easier. Since there's no one linear way to learn Open edX, the subsections below tackles the problem from different aspects.

## (Draft) The Edraak Rampup Process
The list below is meant to help *senior* full-stack software engineers to know about the various technologies that are used in Open edX and Edraak. This is usually too much for someone who's just starting their career, so you should ask for guidance from other team members when you feel lost.

* Read Chapters 1-10 of Python - [From Novice to Professional](https://www.amazon.com/Beginning-Python-Professional-Magnus-Hetland/dp/1484200292/ref=sr_1_1?ie=UTF8&qid=1508070437&sr=8-1&keywords=Python+-+From+Novice+to+Professional)
* Read Chapters 1-7, 12, 15, 18 of [Django - The Definitive Guide](https://www.amazon.com/Definitive-Guide-Django-Development-Experts/dp/143021936X/ref=sr_1_1?s=books&ie=UTF8&qid=1508070534&sr=1-1&keywords=django+the+definitive+guide)
  - The new recommendation is read [Two Scoops of Django](https://www.amazon.com/Two-Scoops-Django-1-11-Practices/dp/0692915729/ref=sr_1_1?s=books&ie=UTF8&qid=1508070478&sr=1-1&keywords=two+scoops+of+django), but the original option is OK.
* Setup edX locally [use this guide](http://edx.readthedocs.io/projects/edx-installing-configuring-and-running/en/latest/installation/devstack/install_devstack.html)
* Read [edX architecture documentation](http://edx.readthedocs.io/projects/edx-developer-guide/en/latest/architecture.html)
* Learn [what the XBlocks](https://open.edx.org/xblocks) are and [how to write one](http://edx.readthedocs.io/projects/xblock-tutorial/en/latest/index.html)
* Learn [basic](http://sass-lang.com/guide) and [advanced](http://sass-lang.com/documentation/file.SASS_REFERENCE.html) Sass.
* Learn [Bi-App-Sass](https://anasnakawa.github.io/bi-app-sass/) for writing LTR/RTL SaSS, and explore how it's being used at Open edX ([example](https://github.com/edx/edx-platform/blob/9f0fba0/lms/static/sass/discussion/_layouts.scss)).
* Learn Git very well and identify development workflows:
  - [Git basics](https://www.atlassian.com/git)
  - [Advancerd Git: Rewriting History](https://www.atlassian.com/git/tutorials/rewriting-history)
  - Install and learn [git-ospr](https://github.com/OmarIthawi/git-ospr) (Optional)
* Learn Ansible:
  - [Basics](https://www.digitalocean.com/community/tutorials/configuration-management-101-writing-ansible-playbooks)
  - [Ansible Playbooks](http://docs.ansible.com/ansible/latest/playbooks_intro.html)
* Get Familiar with the [edx-configuration](https://github.com/edx/configuration) project
* Understand the different components that make up Edraak (check the rest of this document)
* Get a feel for the underlying fundamental data models (and database tables): users, courses etc..
* Get Familiar with AWS and all AWS services including, EC2, RDS, Elasticache, Cloudfront etc..
* Understand Edraak's production setup on AWS (a team member should give you a walkthrouhg)
* Configure local machine to be able to tunnel through SSH to be able to manage servers (again, someone at Edraak should help you with this)
* Get familiar with the different application setups on each server, including file system hierarchy, administrative scripts, logs etc..
  - Mainly learn what's inside the `/edx/` directory
* Take the NewRelic training course
* Familiarize yourself with application/server monitoring on New Relic
* Fix your first bug locally, and verify all is well
* Merge change back into master
* Get familiar with deploying to QA environment
* Learn to deploy to production environment and all necessary steps including AWS and application tasks

## Join the Community
 - Register yourself in the [Google Groups](https://github.com/edx/edx-platform#getting-help)
 - Join the [community Slack team](https://openedx-slack-invite.herokuapp.com/)
 - Get yourself an Atlassian account to use the [edX JIRA](https://openedx.atlassian.net/)

## Become an edX Contributor
So you'd like to contribute to Open edX (and you should, this is part of the job!). Be sure to checkout the links below:
 
 - [General contributing guideline](https://github.com/edx/edx-platform/blob/master/CONTRIBUTING.rst)
 - [edX Documentation for Contributing Code](http://edx.readthedocs.io/projects/edx-developer-guide/en/latest/process/overview.html)
 - [Automated Testing at edX](https://github.com/edx/edx-platform/blob/master/docs/testing.rst)
   * The [latest testing recommendation by edX](https://openedx.atlassian.net/wiki/pages/viewpage.action?pageId=41910988#CodingStandards(WIP)-6.TestingExpectations)
 - Wait, you should know [how to write a good code](http://edx.readthedocs.io/projects/edx-developer-guide/en/latest/conventions/index.html) first! and
 - You should follow the [code style guideline](http://edx.readthedocs.io/projects/edx-developer-guide/en/latest/style_guides/index.html)

### What the Jenkins?
[Jenkins](https://jenkins.io/) is an open source automation server, it's designed to help you to build, deploy and automate any project. Mainly we (and edX) use it to run the automated tests for Open edX.

You may love or hate Jenkins. Regardless, it's your best ally to catch bugs before the users do.

Here are few things that I recommend to do with Jenkins:

 - If the Jenkins build fail, it's usually your fault!
  * There are some cases where it's really not your fault, but Jenkins refuses to run a test. We skip those, but these are very rare cases that should not become a habit! Examples of [skipped tests](https://github.com/Edraak/edraak-platform/search?utf8=%E2%9C%93&q=%22edraak%3A+skip%22&type=).
 - Be patient, a 45 minute build could seem like ages. However, all the [280+ Open edX contributors](https://github.com/edx/edx-platform/blob/master/AUTHORS) have handled it, I'm sure you can do the same!
 - Code quality matters, every bit of it! Otherwise you'll end up with a code that neither you can understand.
 - Create tests when developing at Edraak, just like you would do at when contributing to edX. It's painful at first, but it gets easier with practice.

## The Edraak Platform Components
It can

# (Draft) Edraak PDF Certificates
edX Platform supports multiple types of certificates. However, for historical reasons and the lack of Arabic support, Edraak have developed it's own PDF certificate engine. This engine mainly provides an easy way for course authors to have an Edraak branded certificate with minimum effort. It also allows students to issue certificates on-demand without having to wait for the long queue for certificates generation.

Unfortunately, the Edraak PDF certificates have not had any form of verification. Although verification is something that can be done, it wasn't.

