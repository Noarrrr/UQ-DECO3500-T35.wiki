# Overview
Based on the above research, we decided to develop a mobile application that focuses on these features: downloading, installation and use are simple and quick, helping people to distinguish the authenticity of the information. At the same time, combined with the map application, a warning message is issued before the disaster occurs and is easy to search.


## Natural disasters
>  Although the causes of natural disasters are different, they all have eight socio-temporal stages of a disaster. https://doi.org/10.1145/1460563.1460584  
![](https://doi.org/10.1145/1460563.1460584)


> Natural disasters only take a very short time to bring catastrophic effects to the people, destroy their assets, and also bring catastrophic effects to the society and economy of the region. https://www-proquest-com.ezproxy.library.uq.edu.au/publiccontent/docview/2057255710/abstract/1AC801B7E2214A09PQ/1?accountid=14723
![](https://www-proquest-com.ezproxy.library.uq.edu.au/publiccontent/docview/2057255710/abstract/1AC801B7E2214A09PQ/1?accountid=14723)


## Existing solutions
### Multimedia Rescue Systems for Floods
https://doi-org.ezproxy.library.uq.edu.au/10.1145/3167020.3167052
> “In the recent years, digitalization of disaster management has gained much importance in aspects of response, recovery and mitigation. Often, issues identified in past disaster response and relief efforts include lack of communication, delayed ordering of actions (e.g., evacuations), and low levels of preparedness by authorities during disasters. A rapid response in the event of a disaster requires good situational awareness and fast sharing of that knowledge across the community. We believe that a digital ecosystem based on multimedia computing can address this major challenge in the society. The role of technology in disaster management is to connect, inform and ultimately save the lives of those impacted by disasters. Multimedia analysis must expand to take advantage of this fact to benefit society, in particular, help during disasters. Data driven tools as part of new ecosystem can link resources and need to build an effective platform for use during disasters. To accomplish ecosystem coevolution, creating a collaborative system with crowdsourced data, spatial data, and historical data is essential. EventShop is one such tool used to detect and observe changing real world situations in real-time. Multimedia micro reports are global, powerful, impactful and spontaneous data streams which are obtained from applications like Krumbs, Twitter, Flickr, etc. These micro-reports assist EventShop in building a rescue system that provides rescue responses to victims during disasters. In this paper, we present a framework that uses EventShop and multimedia micro-reports to correspond with victims during one such disaster, the flood.”




### Stream Geo-location Data Processing for Detecting Rescuers in a Large-scale Disaster
https://doi-org.ezproxy.library.uq.edu.au/10.1145/3152465.3154400
> “In a large-scale disaster, it is important for rescue workers to quickly grasp the disaster situation that changes from moment to moment on rescue activities in the field. In this study, we focused on large-scale stream geo-location data sequentially collected by moving sensors such as smartphones. Then we developed a technology which can send a notice to external systems in real-time when the distance between the two streams data becomes closer. In a scenario of Tokyo Inland Earthquake, we assumed one million stream data items must be processed in 5 minutes and our evaluation showed that our proposed method can achieve it.”



### Smartphone-Based Self Rescue System for Disaster Rescue
https://mds.marshall.edu/cgi/viewcontent.cgi?article=2181&context=etd
> “In this paper,
we propose a smartphone-based self-rescue system, also referred to as RescueMe, to assist the operations of disaster rescue and relief. The basic idea of RescueMe is that a set of smartphones carried by survivors trapped or buried under the collapsed infrastructure forms into a one-hop network and sends out distress signals in an energy-efficient manner to nearby rescue crews to assist rescue operations. We evaluate the proposed approach through extensive simulation experiments and compare its performance with the existing scheme TeamPhone. The simulation results show that the proposed approach can significantly reduce the schedule vacancy of broadcasting distress signals and improve the discovery probability with very little sacrifice of network lifetime, and indicate a potentially viable approach to expedite disaster rescue and relief operations. ”

### Flood in Northern Kyushu in Japan
>In a flood in Northern Kyushu in Japan in 2017, people posted fixed-format tweets with tags on Twitter, including area names, landmark names, or street numbers, efficiently obtained rescue information.<be>
![](https://doi-org.ezproxy.library.uq.edu.au/10.1145/3355402.3355408)

### Hurricane Sandy
>Twitter posted 20 million messages about Hurricane Sandy in 2012.
![](http://10.1109/ASONAM.2016.7752432)

### Social functions can help different people
>The researchers also found that social functions can help different people at each stage of a disaster.
![](https://doi-org.ezproxy.library.uq.edu.au/10.1145/3355402.3355408)

### United Nations https://news.un.org/en/story/2021/09/1098662
> "According to the agencies' Atlas of Mortality and Economic Losses from Weather, Climate and Water Extremes, from 1970 to 2019, these natural hazards accounted for 50 per cent of all disasters, 45 per cent of all reported deaths and 74 per cent of all reported economic losses."
![](https://global.unitednations.entermediadb.net/assets/mediadb/services/module/asset/downloads/preset/Libraries/Graphics+Library/25-08-2021-mortality-table-01.JPG/image1024x768.jpg)

### Rescue information system for earthquake disasters based on MANET emergency communication platform
https://doi-org.ezproxy.library.uq.edu.au/10.1145/1582379.1582511
> "Mobile communication system is vulnerable and the loss of communication system and information network may have a catastrophic consequence. This paper analyzes the causes that paralyzed the entire communication systems in Jiji Earthquake and proposes a P2Pnet that uses notebook PCs to construct a MANET based emergency communication and information system. Brief system requirements and system design are presented. Finally, a prototype of Rescue Information System for Earthquake Disasters is presented. "






### Rescue Base Station
https://doi-org.ezproxy.library.uq.edu.au/10.1145/2674377.2674392
> “Natural disasters are, unfortunately, a fundamental part of living on Planet Earth. Earthquakes, floods, tornadoes, hurricanes, and other events will continue to test the strength of the infrastructure modern society relies on, such as communication equipment like cellular networks. In this work, we propose The Rescue Base Station (RBS) a drop-in, solar power compatible, open-source GSM communication system for the scenarios where a large-scale calamity disrupts traditional modes of communication.
The system operates using asynchronously connected autonomous nodes and gathers useful information from users, eventually synchronizing this data across the network using distributed network protocols. It connects people through conventional GSM services allowing calls, SMS and smart phone features when available. The networks also provides a series of services for use during a disaster, such as intelligent call routing, attribute based search on different characteristics (name, occupation and blood group), voicemail services, SMS broadcast alerts, and emergency short-codes, through which a victim can contact available doctors, fire fighters, police and rescue workers.”

## Prototype Design

### Help information and map function
The date, name, gender, group, number of people, health status，contact information, emergency contact，Disaster type， hazard level, needs of the person who needs help… shall be provided.
* Analysis of Rescue Request Tweets in the 2018 Japan Floods （The kind of information that should be included and the need for the map part of the prototype）
https://doi-org.ezproxy.library.uq.edu.au/10.1145/3355402.3355408
> “In this paper, we analyzed the contents and trends of the tweets with rescue request hashtags posted during and after the 2018 Japan
Floods. The number of tweets with a rescue request was larger than that during the 2017 Northern Kyushu Floods. The text of the tweets with rescue requests included area names, landmark names, or street numbers, which could prove to be useful when specifying the place where the rescue was needed. To efficiently and quickly utilize the rescue request tweets and respond with actual rescue activities, it would be useful to have a system, which can display the rescue requests on an online map based on the provided location information.” 
* https://reliefweb.int/sites/reliefweb.int/files/resources/753BA3EC98D0AE21852576A40078B90C-PAHO_CommGuide_ResponseTeams_dec09.pdf (p53,55)

### The role of media
https://reliefweb.int/sites/reliefweb.int/files/resources/753BA3EC98D0AE21852576A40078B90C-PAHO_CommGuide_ResponseTeams_dec09.pdf (part4)
### Classify and retrieve social media information （like Twitter）
https://doi-org.ezproxy.library.uq.edu.au/10.1145/3347146.3359097
### Pictures are good for the rescue. (Consider whether to add photo upload function)
https://doi-org.ezproxy.library.uq.edu.au/10.1145/3331146

