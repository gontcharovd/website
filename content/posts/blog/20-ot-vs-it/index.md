---
title: "Bridging the Divide between OT and IT"
slug: "ot-vs-it"
date: 2022-10-11
categories:
 - Blog
tags:
 - Manufacturing
---

At any manufacturing plant there's both an OT (Operational Technology) and IT (Information Technology) team. OT is responsible for the physical assets of the production process like rolling mills. IT maintains the digital assets like data, hardware, software and the network.


> The OT team generally critiques the IT team for not having the technological understanding of the production process. From their side, the IT team complains that OT has a too narrow vision that prevents them from seeing the bigger picture.


# A brief introduction to the automation stack

The figure below shows the traditional data levels at any manufacturing plant. PLCs, senors and HMI (L1), SCADA (L2), MES (L3) and ERP (L4) have been around for a long time and what is nowadays referred to as industry 3.0. As manufacturers started adopting of the cloud, data lakes became the fifth level (L5). Data lakes store data from all levels and make it globally accessible over the internet.

In industry 4.0 manufacturers try to eliminate the traditional data lake connections via complex APIs (left side of the figure) and replace them with machine to machine network protocols like MQTT (right side of the figure). The goal is to centralize the data from all levels in near-real time in a centralized single source of truth called the namespace. This is referred to as the Industrial Internet of Things or IIoT in short. Even though the concept has been around for decades, most plants have still a long way to go. So what does the automation stack have to do with OT and IT?

{{< figure src="https://gontcharovdata.blob.core.windows.net/images/automation-stack.png" caption="Patsavellas, John & Salonitis, Konstantinos. (2019). The Carbon Footprint of Manufacturing Digitalization: critical literature review and future research agenda. Procedia CIRP. 81. 1354-1359. 10.1016/j.procir.2019.04.026." >}}

# Reasons for the divide

In the plants I've worked at, there was often a divide between OT and IT teams. This divide stems from both teams not communicating enough with one each other. This is mainly because both teams have different responsibilities in the plant. In addition, they usually don't share the same office. OT operates on the L1 and L2 levels of the automation stack. This gives them deep insight into the technology of their particular machine. IT on the other hand, operates on the L3 and L4 levels which gives them a more holistic view of the whole plant. The OT team critiques the IT team for not having the technological understanding of the production process. From their side, the IT team complains that OT has a too narrow vision that prevents them from seeing the bigger picture.

# Digitization and IIoT demands cooperation across all levels

With the rise of the cloud , data from each level of the automation stack is being centralized in a data lake (L5). Managing the cloud infrastructure is the responsibility of IT. However, given that L5 connects to all the lower levels, this requires communication between L5 and all the automation levels beneath it. This means that IT needs even more support from OT for their projects. This problem is magnified when the IT team is located outside of the plant and/or works remotely. This is often the case with teams of data engineers and data scientists than strive to implement machine learning projects at plants. IIoT takes this problem to its extreme.
 
> What variables represent temperature sensors in your local database?

Having been a process engineer working in OT and currently working as a data engineer in IT, I realize that approaching OT is a delicate issue. Often my IT team needs input from OT for our digitization projects. For example, we need to know what the name is of certain signals of their machine, i.e. "what variables represent temperature sensors in your local database?". More often, our request is more complicated requiring a considerable time effort from the engineers of OT, e.g. "can you explain us the physics of this process?". To OT, in this case the process engineer, this request is essentially additional work from which they derive no immediate benefit.

# Serving instead of requesting

There is no clear-cut solution to bridge the historic divide between OT and IT. Likely, integrating OT and IT will require organisational changes that will take time. However, one approach that I personally found effective is to reframe the way IT approaches OT for information. Instead of IT requesting time and support from OT for *IT's own project*, they could frame their message as supporting OT on the plant's digital transition of which OT will inevitably become a part. 

At the end of the day, technological progress cannot be stopped. On the contrary, its pace will only increase. The message then becomes: "Dear OT, as you probably know our company decided to digitize this process. Will you help us to make this process as smooth as possible *for you*?
