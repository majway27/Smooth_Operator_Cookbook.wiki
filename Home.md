# Welcome to the Smooth Operator Cookbook (SOC).
## Thanks for checking this out.  All content is _subject to change_ and falls under the Creative Commons Public Domain.
## Definitions/FAQs/Important Signage
- **"Smooth"** in this context implies the following inherent attributes: "expedient", "functional", "reliable", "reproducible".
- **"Operator"** means doing DevOpsy stuff, an actor in engineering activities.  A 2017 operator collaborates to produce solutions in a highly abstracted and software defined runtime environment (opposed to racks of baremetal and special snowflake glue scripts).
- **"Cookbook"** in this context means suggested solutions based on accumulated real-world experience of the author(s).  We don't pretend this is your best option, but simply approaches that we have found valuable (and confirmed to work).
- **"Bootstrap"** is used generically to be representative of small team operational concerns, like an early startup.
- **"Enterprise"** is used generically to be representative of large team operational concerns.
- **(EN)** Editors Note, topical commentary that is promised to inspire or annoy readers at a minimum.
- **(Spec)** is used to identify where our guiding functional spec is being addressed.
- **(Debt)** is used to identify where we are making a trade-off or deferring work in response to resource scarcity or tactical decisions.
- **($)** Will be used to indicate care must be exercised to avoid undesirable financial impact.
- **(!)** Will be used to indicate a important point.
- **&trade;** You'll see some trademark symbols used on things that aren't real brands or products.  This is an IT cultural custom to signal hard-learned lessons or highly prevalent concepts.
- Tricky stuff 
    - Means `type this command`
    - Means **Click this Button**

## Proper Mission Statement
- **Scope and Intent:** The goal of the SOC is to share knowledge of (software) platform and runtime engineering topics.
- **Audience:** Anyone with a interest in the subject matter.  Tasks that are easily googled & executed will be skimmed over.
- **Feedback:** Collaborative interaction is welcome, the author(s) see this as a living document.  Please use project's issue tracker to submit questions, comments, concerns.

## Structure
- Segment by need:
    - [[Bootstrap Hero Cookbook|Bootstrap Hero Cookbook]]
    - [[Enterprise Hero Cookbook|Enterprise Hero Cookbook]]
    - [[Operator Best Practices|Operator Best Practices]]
- Functionality themes
    - [[Planning|Functionality-Themes#planning]]
    - [[Runtime|Functionality-Themes#runtime]]
    - [[Reliability|Functionality-Themes#reliability]]
    - [[Care and Feeding|Functionality-Themes#care-and-feeding]]

## Intro
1. In the old days, the "**Code**" made up a SAAS product, and everything underneath was "**Infrastructure**".  
    - A small portion of infrastructure was software oriented (middleware, ops scripts, OS packages with config files), but quite a bit was bare metal with a lot of "trapped" config.
    - Example: A firewall with configuration that was not easily stored in version control or fluidly installed via automation in a implementation or disaster recovery scenario.
1. In modern times, software defined infrastructure is mainstream, affordable, mature, and has a moderate learning curve.  
    - Now the majority of that "trapped" config and baremetal functionality can be programmatically defined, implemented, and maintained.  
    - The IAAS  provider operates baremetal, but it is invisible to the consumer (you).
1. This means that modern SAAS shops often have two major production channels:
    - One or more "**App**" teams 
        - **Product:**  Builds and maintains functionality that expresses **Business Logic**.  
        - **Primary Consumer:** Is an **external**, "paying" customer who solves a problem with the business logic.
        - Team size typically sees some growth alongside _App_ growth.
        - Automation is key to maintaining team responsiveness to **external** customers (feature and defect).
    - A "**DevOps**" team 
        - **Product:**  Builds and maintains functionality that expresses **State Management**:
            - Runtime platforms for the business logic are built and held to a defined configuration.
            - Appropriate environments receive business logic updates based on lifecycle rules.
            - [[Targets themes|Functionality-Themes]], minimal human participation.
        - **Primary Consumer:** is an **internal** customer, primarily the business logic team above.
        - Team size typically remains small as _App_ portfolio grows.  
        - Automation is key to maintaining team responsiveness to internal customers (feature and defect).
        - Executes "smoothly" :)
1. This cookbook is oriented to the team producing the State Management product.  Please follow the link of interest:
    - [[Small Team Operations "Bootstrap Hero"|Bootstrap Hero Cookbook]]
        - Small team problems
        - Single "App"
        - Small Customer Base
    - [[Large Team Operations "Enterprise Hero"|Enterprise Hero Cookbook]]
        - Large team problems
        - Multiple "App"
        - Large Customer Base
    - [[Operator Best Practices|Operator Best Practices]]
        - Battle tested self-performance patterns