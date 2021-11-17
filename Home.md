# General rules
A task is meant to be "monolithic", and something we can do in less than a day, few hours at most.
But there is also some cases when we do something, a project for example, that can't be done in a single day, but needs several hours a day,
for a month or more.
Sometimes, there is no "end", like exercising, these tasks can be repetitive and "infinite" 

Here some examples:
- run few kilometers
- work on a project
- servicing a car
- buy something on internet
- send an important mail
- work on a car restoration
- read a book
- buy Christmas gift
- bring your dishwasher to the after-sales service
- going to the doctor

## Questions
Tracking tasks help to have an insight of how we use our time. 
These are some questions should be answered if we need:
- How many kilometers did i ran ?
- How many time did i spent reading war and peace ? How many time did i spent reading books ?
- how many time did i serviced a car ? How many time did i serviced my Land Rover ?

## Task categories
We can try to split tasks in these informal categories:
- **repetitive tasks**:
   - sports, running, doing push ups..
- **rare tasks**: something you do once in a year, maybe less, but still repeatedly
   - buy Christmas gift to your family
   - servicing your car
- **followed tasks**: You can't do it all at once, but it have an end and can be finished after several sessions
    - read a book
    - restore a car
- **One time tasks**: likely to be never done again, can be done in one go
    - bring your dishwasher to the after-sales service
- **Expected tasks**: They are linked to a specific date, and have to be visible in the calendar before done
    - Going to the doctor's rendez vous the 10th of march

# How
## How it's now supposed to be used
Tasks are are cards on the side, regrouped into dropdown lists by tags. Tasks can have multiple tags and thus one task can be in multiple dropdows.
Tasks (cards) can be drag n dropped on the calendar, **in the future??** or in the past. They then disappear from the tag list.
- For basic, **one time tasks**, they are either created on the fly by cliking on the date in the calendar, or added to the tag list, filling only name
and description. Once they are dropped on the calendar, dates are added and they disappear from the tag list, and are considered done.
- For **repetitive tasks**, they don't disappear from the tag list, they are instead copied into new tasks, in the calendar. They may change color from green to red if they were not copied in a "long" period of time. A "mother" repetive task, with no dates, is not altered and is copied into basic tasks
- For **expected tasks**, we have to check a flag "expected", and fill the dates. Then the tasks still appears in the tag list, and we need to check a "done" flag that appeared for clearing the task from the tag list.



## How it was supposed to be used
Tasks are are cards on the side, regrouped into dropdown lists by tags. Tasks can have multiple tags and thus one task can be in multiple dropdows.
Tasks (cards) can be drag n dropped on the calendar, in the future or in the past. 

# Data Model

## Old version

### A task:
- linked to one or several `daterange` (m2m!)
- linked to one or several `tag` 
- `name` and `description`
- `done` flag: When true, task is removed from the tag list
- `archived` flag: When true, task is hidden from every where. Almost a delete

### A Sheduled Task:
- `many_tasks`: regroups tasks

### DateRange
- `start_date`
- `end_date`
- `task_myset`: m2m to Task, but should be a foreign key. It's just a "mirror" to task m2m.

### Tag
- `name`
- `description`

### Pros
- With DateRange a task can be splitted between uncontinous time intervals

### Cons:
- DateRanges can be orpheans when no tasks is linked to. Cascade delete no working because of stupid m2m, still task are never deleted yet but unlinked from dateranges.

## New version

### A task:
 -  `name` and `description`
 - `start` and end `datetime` (a task can no more be split across several period of time. We can use instead tags or else to link tasks with each others)
 - can have multiple `tags` (m2m)

### A tag:
- `name` and `description`

### Pros
- It's simpler, we remove the `DateRange` model

### Cons
- A task can no more be split into several period of time. Instead we have to create multiple tasks, and link them with tags.
