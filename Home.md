Welcome to the INV wiki!

Inv stands for "Intertwined Network Valuables". Implemented in Groovy, it allows to connect all your operating systems, middleware, applications and tools together. These are _Network Valuables_.

## Why ?
At the current pace new tools and frameworks releases, there's always a gap between your existing infrastructure what's coming next. So, for different needs or requirements you need to balance a lot of different iteration of technologies into your ecosystem.
Indeed, there's no big deal seeing a business using AS/400 with some C++/C# for fatclients with Java Web/Webservices using Websphere version 7, 8 and 9 simultaneously. The real matter is not "what" since it evolves with new needs and exceptions from your clients. The matter is _how_, and even, _how efficiently_. How efficiently you do manage your ecosystem will impact directly your ability to surpass expectations. 

Imagine renovating your bathroom (old-to-new) with your grands tool's, your parent's tools and your own tools. Some require force, some wired electricity and other works on battery. There are different brands, different types. Some are nearly new and others on the edge to the bin. Then, your significant other tells you "Honey, you have 3 weeks to complete this sprint including the user story "destroy bathroom" and  "clean everything" and "put it back together, but nicer and 'new-er'" feature." To yourself, "But I don't even know what's working, what's not, how it used to work, who used it, ..." 

Yep, we all have been thru this once in our programming life. Hopefully (or not), our story does not end here.

After our 3 weeks, exhausted, disappointed, stressed and satisfied you did achieve a good result in the end, you came to the conclusion that "it's the last time, I mean, really the last time". "We need to automate, script or whatever this thing. " And, with a magical input "Everything's will be ready in an instant".

This is where Inv comes into the play.

## What ?

Inv helps you to get through your own ecosystem. Sometime people quit, get a promotion, documentation is lacking, you're working with legacy's-legacy. Inv is a multi-purpose automation tool to connect all your _Network Valuable_ together and sync their respective process together. Inv allows to write efficient, simple to use script instructions to sequence, to keep, to check and to automate your internals processes for which will take care of your ecosystem. Script your _Network Valuables_ has each one of them were webservices. Also, since Inv uses scripts, it's easy to managed under a SCM with all your other apps. In the end, your source code is the only valid source of information of your ecosystem.

Let's drill down an example

I'm hosting an app on a Server. Quite simple... not.
When can I deploy ? Does it use Docker/Kubernetes, Tomcat, IIS, Weblogice, ... ? Who has access to the server ? What is the OS ? Is it up ? Is there already something deployed there ? Do I need a database to boot up ? Where is that database ? What is the JDBC/ODBC connection URL/key ? Does the schema exists ? Is it up to date ? Am I in the production, development or QA environment ? Do I need to send an email to a "owner" ? ...

These are all valid questions that require a valid answer. Automated processes tends to last longer and give better answers to those questions. So, one script per _NetworkValuable_, everything is responsible of their own box, nothing more, nothing else.

## Key concepts
* Convention over configurations
* Automation over processes and protocols
* Responsibility is a core requirement

## Cool, but how ?
Inv uses Groovy since it's the best suitable for DSL programming. DSL allows easy to understand scripts to be develop and shared amonsgt your colleague from different background. It also allows you to define your own data and callback structure without any other tool or framework. This is the key factor that made Groovy the most suitable. 




