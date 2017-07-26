# Welcome to the Smooth Operator Cookbook (SOC).
## Thanks for checking this out.  All content is _subject to change_ and falls under the Creative Commons Public Domain.
## Definitions/FAQs
- **"Smooth"** in this context implies the following inherent attributes: "expedient", "functional", "reliable", "reproducible".
- **"Operator"** means doing DevOpsy stuff, an actor in engineering activities.  A 2017 operator collaborates to produce solutions in a highly abstracted and software defined runtime environment (opposed to racks of baremetal and special snowflake glue scripts).
- **"Cookbook"** in this context means suggested solutions based on accumulated real-world experience of the author(s).  We don't pretend this is your best option, but simply approaches that we have found valuable (and confirmed to work).
- **"Startup"** is used generically to be representative of small team operational concerns.
- **"Enterprise"** is used generically to be representative of large team operational concerns.

## Proper Mission Statement
- **Scope and Intent:** The goal of the SOC is to share knowledge of (software) platform and runtime engineering topics that the author(s) think(s) other peers of varying skill-sets would find valuable.
- **Feedback:** Collaborative interaction is welcome, the author(s) see this as a living document.

## Structure
- Segment by need:
    - [[Startup Hero Cookbook|Startup Hero Cookbook]]
    - [[Enterprise Hero Cookbook|Enterprise Hero Cookbook]]
    - [[Operator Best Practices|Operator Best Practices]]
- Functionality themes
    - [[Release and Solution Planning|Functionality-Themes#release-and-solution-planning]]
    - [[Runtime Platforms|Functionality-Themes#runtime-platforms]]
    - [[Automated Testing|Functionality-Themes#automated-testing]]
    - [[CI|Functionality-Themes#ci]]
    - [[Performance|Functionality-Themes#performance]]
    - [[Monitoring|Functionality-Themes#monitoring]]
    - [[Documentation|Functionality-Themes#documentation]]
    - [[Care and Feeding|Functionality-Themes#care-and-feeding]]
    - [[Wetware|Functionality-Themes#wetware]]

## Intro
1. In the old days, the "**Code**" made up a SAAS product, and everything underneath was "**Infrastructure**".  
    - A small portion of infrastructure was software oriented (middleware, ops scripts, OS packages with config files), but quite a bit was bare metal with a lot of "trapped" config.
    - Example: A firewall with configuration that was not easily stored in version control or fluidly installed via automation in a implementation or disaster recovery scenario.
1. In modern times, software defined infrastructure is mainstream, affordable, mature, and has a moderate learning curve.  
    - Now the majority of that "trapped" config and baremetal functionality can be programmatically defined, implemented, and maintained.  
    - The IAAS  provider operates baremetal, but it is invisible to the consumer (you).
1. This means that modern SAAS shops often have two major production channels:
    - One or more "**App**" teams 
        - Builds and maintains a **product** that expresses **Business Logic** functionality.  
        - The primary stakeholder/end user is an **external** "paying" customer who solves a problem with the business logic.
        - Team size typically sees some growth alongside _App_ growth.
        - Automation is key to maintaining team responsiveness to **external** customers (feature and defect).
    - A "**DevOps**" team 
        - Builds and maintains a **product** that expresses **state management** functionality, automatically:
            - Runtime platforms for the business logic are built and held to a defined configuration.
            - Appropriate environments receives business logic updates based on lifecycle rules.
            - [[Targets themes|Functionality-Themes]].
        - The primary stakeholder/end user is an **internal** customer, primarily the business logic team above.
        - Team size typically remains small as _App_ portfolio grows.  
        - Automation is key to maintaining team responsiveness to internal customers (feature and defect).
        - Executes "smoothly" :)
1. This cookbook is oriented to the team producing the stage management product, _DevOps_.  Please follow the link of interest:
    - [[Small Team Operations "Startup Hero"|Startup Hero Cookbook]]
        - Small team problems
        - Single "App"
        - Small Customer Base
    - [[Large Team Operations "Enterprise Hero"|Enterprise Hero Cookbook]]
        - Large team problems
        - Multiple "App"
        - Large Customer Base
    - [[Operator Best Practices|Operator Best Practices]]
        - Battle tested self-performance patterns