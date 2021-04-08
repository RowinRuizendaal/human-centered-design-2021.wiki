### Test link

https://zealous-wilson-18e6e6.netlify.app/

### General

#### Can you tell us something about yourself?

- 44 years old
- Lives with 2 children and a wife
- Marijn is a technical chief architect. He ensures that all metadata for almost all music in the world is correct

#### Favorite color / music style

- 'Takkeherrie' metal/death metal
- He is not into the colors. ALWAYS dark mode


#### How do you use your devices?

- 3 beeldschermen
- Alles open laten staan.
- Keyboard, trackpad

#### Where are your biggest pain points when using the internet?

- The less he has to do, the better

#### Do you have examples of sites you enjoy using?

- Editor: Vi (m) If not, VI (m) shortcuts in other apps
- Komodo editor
- Browser: Chrome



### Datepicker

#### What is your goal for using this date planner?

normally go to the office in Amsterdam every week. For me, that app is a tool with which you can book a trip. Then they have one of those things at the station that you can ride on to get on the train. I have to arrange that 1 hour in advance. Imagine that I am in the office and would like to arrange a train within a short time. When I get home I do it very differently, then I go out in the morning and then I have already figured out which train I want to take the evening before.

#### Is there a specific route that you often travel on?

Most often from Eindhoven to Amsterdam

#### How far in advance do you plan your trip?

from 1 hour in advance or 1 day in advance. It is not possible to book more than two weeks in advance.

#### What are your current bottlenecks with the websites you often use?

Prefers to set his choices by default, so he travels more often from Eindhoven and Amsterdam and vice versa, this option would be faster and better for him. The flow of the current NS website is not going well, we can optimize it here.


### Notes

> If I have a travel book, what are the chances that I will book a trip in a year?

> On arrival you usually know what time the train will leave from your station, on the return journey you may still get stuck somewhere so that the time changes.

> More of travel books in a short term

> Making it even simpler, removing from the month, year (you can retrieve this with javascript, for example, so that he has to do less work



### to-do for prototyping


The testing has shown that it should be as simple as possible for Marijn, by which I mean to say that we should not make extra unnecessary steps/designs that are not relative, think of: entering year/month this could be solved by Javascript which automatically looks at the system value what month and what year it is.

Also don't forget to mention, during testing we also had the option to add a progressive disclosure, because it was the intention that Marijn went through the prototype step by step, only this is not useful for him because it is too much.

The steps that I am going to take is to make a dark theme travel planner, in which I will use a lot of javascript, such as automatically filling in the year & month so that I take this burden off Marijn.

Adding buttons with default values:

- I want the train from Eindhoven to Amsterdam in an hour

- I want the train from Amsterdam to Eindhoven in an hour

<<<<<<< HEAD
These buttons will redirect Marijn to the [ns](https://www.ns.nl/) website via a URL query, where the information is automaticlly being filled in


Proposal color & font:

![Theme](https://raw.githubusercontent.com/wiki/RowinRuizendaal/human-centered-design-2021/img/opzet1.png)
=======
These buttons will redirect Marijn to the [ns](https://www.ns.nl/) website via a URL query, where the information is automatically being filled in
>>>>>>> d3dafc0e3004b12f20f11585d92b016c268627ca
