## Overview
HomeBase is your ultimate trip planning companion, designed to take the stress out of organizing vacations. By seamlessly integrating with Google Maps, HomeBase allows you to group your favorite places, events, and activities into a comprehensive plan tailored to your family's interests. With HomeBase, you'll get optimized routes that ensure you can do everything you want, saving time and maximizing your experience. Whether you're planning a weekend getaway or an extended holiday, HomeBase helps you create a clear, efficient, and enjoyable trip plan that keeps everyone happy and on track.

## Team
* John Tappen
* Adam Rounsville
* Amisha Choudhary
* Alfredo Rios
* Matthew Thorin
* Minami Ford

## Deliverables
1. [Organization Chart and Role Requirements](https://github.com/cs428TAs/f2024/wiki/HomeBase-%E2%80%93%C2%A0Org-Chart-and-Role-Requirements)
2. [Weekly Status Reports](https://github.com/cs428TAs/f2024/wiki/HomeBase-%E2%80%93%C2%A0Weekly-Status-Reports) 
3. [Project Requirements](https://docs.google.com/document/d/1_HjEo3Z3yFUrl3GE6hv-anEqbfjdcJMvjwwWuv0-g6c/edit?usp=sharing)
4. [PERT and Gantt Charts](https://byu-my.sharepoint.com/:w:/g/personal/amishac_byu_edu/Eb3oDMPIKUNGgmCdYny7-6YBAYlUv0SG6MGfYDL5oz_IYg?e=LGO9KA)
5. [Architecture and Design](https://docs.google.com/document/d/1IEX3mrpJgk3teCSH12DAuYXqxNHaYw8IbRfDKlPKDk0/edit?usp=sharing)
6. [Test Plan and Specification](https://docs.google.com/document/d/1zejRbC5OkL4Tiqg7cyFZ6KugOno8N8oUJ98pqaxyi8E/edit?usp=sharing)
## Design
### Design Doc
[Design Doc](https://docs.google.com/document/d/1XVI9xbByIJJCWi6W0VKOSh84-gYG2PiKpzQCAvZBCf0/edit)

### UI Mockup
<img width="688" alt="Screenshot 2024-09-16 at 11 54 48 AM" src="https://github.com/user-attachments/assets/33bfd7fe-173f-4cfd-b8ca-2f055cfe4ba7">

## Features
### Activity Selector
- Able to make groups for activities, and then add certain activities to the groups.
- Each activity should have a description that can be added to it, as well as a group that it is tied to.

### Daily Plan
- You should be able to select a day and add activities to that day.  
- When clicking trip optimization, the site should provide you with a daily plan of those activities, and the most efficient way to do all of those activities. 
- Hitting add to calendar will add these to your calendar and where you can move them around.

### Trip Optimization
- Hitting the trip optimization button will provide the user with a visual map of the best route and path that you should take to hit all of the things. It can also provide when things close, and other information submitted can help it know how and when to optimize.

## Components
### Web Application

#### Frontend
- React.js
- HTML
- Typescript
- CSS

#### Backend
- FastAPI
- Python

#### APIs
- Google Maps API