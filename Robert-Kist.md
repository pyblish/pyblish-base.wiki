Safe-keeping a few responses from Robert Kist at Tech-artists.org.

http://tech-artists.org/forum/showthread.php?4874-Open-Source-Publishing-Development/page3

Points:

1. Artists prefer a quick test-fix-test-fix tool
2. Final submissions may take long and that's ok, they are mandatory.
3. Checking should never automatically fix, fix should be a separate, voluntary process.

---

**TheMaxx**: We have a scene validation tool that is plugin driven, so we can add new tests simply by creating a class and the tool will pick it up. As mentioned, it simply reports all errors instead of stopping at the first. It also keep track of what object or sub-object had the issue so the user can click the error line and it selects the object. There is also a repair tool that follows this same design, except it is aimed at things it can actually fix, e.g. construction history.

We have a third tool for organizing scenes, e.g. naming, layers, grouping, etc. This one is tricky and can be slow on large scenes. We have defined some very specific and sometimes illogical rules for how things are organized in the scene.

The reason we split these up is that some operations can be slow on large scenes or completely unnecessary.


I did have a question, how is any of this going to be useful outside of maya? or max? or whatever? To do any meaningful checks on the content, you're going to need to be within the app in some fashion.

**Robert Kist**: As TheMaxx says, plugin driven is the way to go. We have a similar tool, based on Python with runs modularized checks in Max and Maya, and then records them in a DB. We've been using this for a few years now and it works very well. 

However we found that users use the tool in both ways described above. Because they use them in different scenarios.
Scenario 1: the artist just wants to finish up an asset and fix errors one by one. In this case running all the checks is not always useful, especially if your checking process takes long (i.e. longer than 30 seconds!). Artists prefer a quick tool where they can check-fix-check-fix-check-fix until they fixed all the errors.

Scenario 2 occurs when submitting assets for review, delivery, pyblish or any other workflow milestones. In this case the check is mandatory, and it must take as long as it takes. Having a "check farm", like some clients do, can be useful. Also ensure you have an override mechanism. Especially in games there are often exceptions, but they must be okay-ed by a higher authority.

We also find it useful to have "fix" buttons that try to automatically fix errors. However checking itself should just do that: check. But never fix, unless the user approves.
Having documentation available how to fix reported errors is also very important. People also need to be able to view checklists, so they understand, what to do and what not to do while working. We also have a function to select the asset and the problem (e.g. select verts, polies, etc.)

Finally, automated checks never cover 100% of checking. You must have a process in place (ideally supported by tools) to ensure checking happens for things which are not automated. If people skip the manual checks then you're not much better off than leaving things to chance. So while you develop the pipeline, make sure you also develop a QA management process to go with it. The pipeline then supports that process.


Yup. Gotta put some thought into this. As outsourcer we have just so many requirements. Just checking in Maya and Max is not alone. In games you'd ideally love to interface with Unity, Unread, Photoshop and, to a lesser extent, ZBrush.

Also, writing checking modules has to be QUICK and EASY! Naming convention checks take up a lot of work. Naming conventions for layers, objects, materials, textures, files, directories, but also relationships between names, e.g. if material X is named like that then obejct A, B and C must be named like that, and so on. 
Checking texture formats - linear, gamma, HDR properties, etc. also is very common and whatever system you choose should make it easy to pick 3rd party libraries that allow for checking all this.

Your challenge with checking plugins will be:
* reduce dependencies on specific compiler, Maya versions to allow for greater (and quicker) re-use
* reduce boiler plate code and compile times for quick development
* develop testing tools to avoid that a broken check plugin takes down your entire system
* develop a way to easily distribute plugins to each project

---

Unrelated question to QA: what sort of architecture are you guys using for your pipeline? I've come across a few pipelines so far, but one thing that bothered me was that most were very inflexible and thus hardly re-usable. Most of the time you had to disassemble them and assemble a new pipeline. But that took time.

I've been wondering, do you have some sort of modular approach in mind? I'm thinking along the lines of service based architecture (or even CBSE), where you could take components, like a QA checking component, a reporting component, a revision management component, a workflow management component, and re-arrange them in any way that supports your production workflow. This is based on my belief that a pipeline starts as a process definition, and all the tools (shotgun, tactic, P4, etc) just exist to support this process, and that they should adapt to it as far as possible (rather than the other way around, process adapting to tools).

---

Sorry for being lengthy, but I pretty much concerned myself with QA on the art production side for the last 3 - 4 years...

As I said a pipeline is a process, defined and carried out by humans and (often) supported by pipeline tools. But it's totally possible to have a pipeline without any scripting involved. It's just more cumbersome. But you have to start from there to understand how you can fit tools into the process.

First when defining a QA process you have to answer the questions WHO, WHEN, WHAT?

WHAT are the steps your QA process must carry out?
* technical checks
* artistic checks
both decide if an asset passes or fails
* other: defining checklists, usage monitoring, auditing for correct use/abuse, etc.
(side note: think about exceptions. What if your art brief consists of 100 assets, each with a distinct and defined poly-count? is your checklist handling system flexible enough for such things?)
(side note: if you allow e.g. ADs to override assets despite failed checks, you need to monitor and audit, to avoid abuse by ADs/Producers who want to take shortcuts which compromise quality)

WHO carries these steps out? This depends on your studio org and the people you have available. For most tasks the roles are pretty set though: you usually have someone who does the planning, someone who is technically knowledgable, someone who is artistically knowledgeable and the artist. Often there's an overlap. In your process you need to define who makes which decisions, who becomes active at which stage and who needs which information and when they need this information.

WHEN? This defines the checking process. E.g. when do reviews take place? When do technical checks happen? e.g. after each production step? before export? daily? Depending on the assets, and the project's focus on quality, this can vary a lot! You could work on a character that takes 30 days to produce, or on small scale props where your artists churn out a dozen a day. Assets can be very high poly or low poly.

Once you have answers to all this, your process is defined.
Next: how can you support this with tools? And at this point the re-usability of most pipelines break, because they're not flexible enough.

Let's break down the WHAT some more:
Remember, ALL checks must pass for the asset to pass (at least in most cases :) )
1. technical checks which can be automated
2. technical checks which cannot be automated and must be checked manually
3. artistic checks which cannot be automated and must be checked manually
(without point 2 and 3 your checking will be incomplete)

point 3 is obvious. You cannot check if the asset conforms to a concept or an art style.
point 1 are checks which are generally applicable to a whole group of assets: like naming conventions, freeze transforms, etc.
point 2 are checks which cannot be automated due to things like:
a) time/skill/budget constrains: your programmers just do not have time/skill/budget to implement this check (and trust me this WILL happen, we got over 100 different checks and still clients can think of new stuff! ;) )
b) technical limitations: your check framework doesn't support (or integrated with) whatever tech it needs for the checking
c) technicalities which need human judgment: e.g. the arrangement of edge-loops for good animation/rigging, or anything that needs to be manually checked because of a) and b)


The manual way:
1. after the workflow is defined, people know whom to inform, and when to inform. 
2. they know who needs to attend reviews, what the review standards are, and who makes the decisions
3. decisions are hopefully(!) recorded in writing (e.g. Excel, e-mail) and not just verbally
4. new tasks will be created (for the next production step, or for any fixes), e.g. in Excel, or also just verbally

The automated way:
Your pipeline can only hope to fully automate (i.e. no human intervention) point 1.
However, a bad pipeline would stop here, and totally forget about the 2 other checks that need to be carried out by humans (point 2 and 3)!
A good pipeline would now offer a system to collect the decisions of these 2 other steps as well, and integrate with whatever data it collected by itself. 
To do this, the pipeline must still rely on human being to manually enter the results from the manual checks. This is where the pipeline must work with people like the AD/Lead for art check, a TA/art-QA for tech check, and maybe a producer to schedule follow up tasks (if your pipeline tools are flexible, you could also update/spawn tasks in systems like Jira or Hansoft).
For this the pipeline tools must know the WHO and WHEN. I.e. you need a way to define your process and actors and make it understood to the pipeline tools (another thing where most pipelines become inflexible and bound to one certain way of doing things)

You see, the actual pipeline tools do very little: They do automated checks and provide glue/communication between the human parts of the pipeline.
However, especially with the communication a pipeline can contribute tremendously to the success of art QA!

Another issue to think about is how to interweave QA with production steps. QA at the end is bad. The later QA happens the more you have to undo. Optional QA is usually as useful as no QA. Checking results which are not monitored and taken into account in decision making are useless. A pipeline and its process must ensure these problems do not happen. This is one of the few times where I think it is actually okay for a pipeline to be inflexible.

Summary: for QA focus on the entire process, and ensure your tool is aware of it and supports it by taking information, generated outside, into account.

Unfortunately I haven't come across much good literature about software QA, and most if it is geared for very formalized environments dealing with code (also be warned, it's a super dry subject! which explains the bad reviews), but yet I found these books quite helpful when understanding that QA is really about process, and what methods it uses: http://www.amazon.co.uk/Software-Tes...re+quality+crc
http://www.amazon.co.uk/Software-Qua...lity+assurance (even though this one gets better review, I feel it's even more abstract)

Finally, there is another reason why your pipeline/QA tools must be flexible: Process improvement (think CMMI & Co). If the QA process needs to change, your pipeline needs to change (because people shouldn't be slaves to a pipeline ;) ) I know a lot is very hard to accomplish, especially the desired (required) flexibility. But that's imho one thing where pipelines need to improve most. And that's also what will decide if your pipeline is generic enough to be re-used and shared by many projects.

---

There's absolutely no argument about the usefulness of automated checks.

However the reality is more complex. I work in an outsourcing studio and we work from clients small to big (EA, Ubi, Naughty Dog). Mobile to Gen4. From weeks to up to a year, and on pretty much all platforms. We often have 20 to 40 concurrent projects.
Please believe me when I say that the creativity of our clients, but also artists, for what can possibly be checked knows no bounds ;)

On good projects we reach a coverage of technical checks of 90%. On bad projects maybe 30% to 40%.

Why is that? First we don't have a huge team. We have to prioritize which project deserves it. e.g. writing a check for 1 week for a project that lasts 2 weeks isn't useful. Some stuff we cannot do to technical limitations. For some we lack the skill. For some we lack support in Python (or time for homegrown solutions). Some technicalities still require human checking, such as topology. And then there are a lot of "throw away" checks - they are project/client specific, i.e. specific to their engine or workflow, and they cannot be re-used. 

Trust me, you will never be able to have 100% of technical checks automatically covered. Although I would welcome an algorithm that can detect funny edge loops and tell me if the make sense or not ;)

Which leads to the issue of trust and skill. I agree that whoever you hire should know what they're doing. But that's not QC. That's just trust. ...like the saying goes "trust is good, control is better". And you will encounter people who try to take shortcuts. I've encountered this in every studio. When the deadline gets closer the time for quality gets shorter; People will sacrifice long term gains for short term gains (instant gratification) of making whatever milestone. Things will be hectic, there may be crunch and people's time and attention will be limited. People will be tired and more mistakes will happen. At this point control is essential. But also support from AD and producer to ensure Quality isn't just lip service, taking a backseat when it counts most. i.e. Quality isn't optional. And too many shitty games prove that. Whatever short term gains you get, it will all be nullified in the long run. E.g. when broken assets cause a chain reaction throwing the rest of the pipeline out of whack. If you're serious about QC then you control - always, and exceptions should be difficult! Or else they'll happen all the time and your QA process is useless.

---------

Regarding Shotgun and other tools. I would expect a modern pipeline to not exist in isolation. We already have isolated tools, which are ignorant of the rest of the pipeline: Max, P4, Photoshop, Hansoft. A pipeline which is just a bigger isolated tool wouldn't be very useful. The major work of people like ADs, TAs, Producers is to coordinate these tools and its users, via tools, excel sheets, e-mail, meetings, etc. If I want to check the history of an asset I have to go to P4, the wiki which holds the production brief, the excel sheet which holds the estimates and Hansoft which holds the tasks. Good pipeline tools would help me to connect all of this, so that e.g. I cannot open assets for which I have no task. That I can easily access the brief or wiki that belongs to my asset. That I can follow communication, production status (where in the pipe is it), estimated time left, time spent, users working on it, QA-status, number of change requests easily, and not dig around manually in many isolated systems.

This is all likely beyond the scope of your work, but if you make your pipeline open so that TAs can easily push and pull data to/from it and thus create these connections, then you'd be doing everyone a great favor! In my company we started offering RESTful interfaces for some services, and I think a service oriented architecture could be quite useful in that regard, to provide better interoperability.

---

There's absolutely no argument about the usefulness of automated checks :)

But I don't think you will ever get rid of manual checking, unless you employ an AI. 
For example, how do you check edgeloops?
* Do you trust the artist? But trust is not control. And when deadlines are tight, people will take shortcuts and/or get sloppy due to stress and crunch.
* Do you just hope the art director will look at it? Do you have a way to ensure he does? 

What I'm trying to say, if you leave a hole in the QA process, you might just as well not do QA at all because in the end it'll be pure chance again if an asset breaks the rest of the production pipeline or not. But since you cannot possibly automate everything, you need to think of how to make your tool aware of the decisions made by the human actors in the pipeline. We also found it useful to educate producer when and how often to do checks and how to coordinate manual and automated checking. i.e. we have them tips how to coordinate the tool with the production process.

Another reason for manual checking: it's cheaper. In the business world it doesn't matter if you can technically implement something. It matters if it's financially feasible. 
Example: I will not spend 1 week developing a check for a project running 2 weeks. I will not spend 1 week developing a check that gets run on 3 assets. I will not spend 1 week (i.e. 40 man hours) for a job that can be manually checked in 5 man hours. 
And, from looking at our own check base, I can say we have maybe 50/50 generic re-usable checks and the rest client/project specific checks (*). This means we'll not any time soon be able to say "we can stop developing, we covered everything". Clients will have new requirements and tech will keep changing.

(*) I work for an outsourcer, we have up to 40 concurrent projects. AAA to small scale mobile and Facebook games. 1 week to 1 year production time. And clients are super super annoyingly creative in coming up with obscure things for us to check. And cost/benefit analysis plays an important part in deciding checking strategies for assets.