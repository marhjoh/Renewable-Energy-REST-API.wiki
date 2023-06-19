This project is related to the course **Cloud Technologies Course (PROG2005), Spring Semester 2023**, taught at NTNU, Gjøvik.

The project consists of a REST web application in Golang that provides the client with the ability to retrieve information about developments related to renewable energy production for and across countries. The application uses an existing webservice and an own data-centric webservice to gather and expose data via endpoints. The service allows for notification registration using webhooks, and it is dockerized and deployed using an IaaS system.

## REST Web Services
The REST web service used for this purpose are:

- REST Countries API (instance hosted for this course)
   - Endpoint: http://129.241.150.113:8080/v3.1
   - Documentation: http://129.241.150.113:8080/
- [Renewable Energy Dataset](https://drive.google.com/file/d/18G470pU2NRniDfAYJ27XgHyrWOThP__p/view?usp=sharing) (Authors: Hannah Ritchie, Max Roser and Pablo Rosado (2022) - "Energy". Published online at OurWorldInData.org. Retrieved from: [https://ourworldindata.org/energy](https://ourworldindata.org/energy)

## Technologies
- Golang
- Docker
- GitLab
- OpenStack

## Project members
| Name | E-mail | Discord | Field of study |
|------|-------|---------|------------------------|
| Sander Tøkje Hauge | sandeth@stud.ntnu.no | Sandiss#5586 | Computer Engineer |
| Kjetil Karstensen Indrehus | kjetikin@stud.ntnu.no | Kjetil#3225 | Computer Engineer |
| Martin Hegnum Johannessen | marhjoh@stud.ntnu.no | Hejo#8587 | Computer Engineer |

## Documentation
All of the documentation can be found in [Requirements Specification](https://git.gvk.idi.ntnu.no/course/prog2005/prog2005-2023-workspace/marhjoh/assignment-2/-/wikis/Requirements-Specification) and [System Documentation](https://git.gvk.idi.ntnu.no/course/prog2005/prog2005-2023-workspace/marhjoh/assignment-2/-/wikis/System-Documentation). During this project we have used issues and milestones active. We have worked on this project both during lectures, over Discord and individually. More about our work dynamic are able to read about under "Group Dynamic".

## Project Assignment
The project assignment can be found here: [prog2005-assignment-2](https://git.gvk.idi.ntnu.no/course/prog2005/prog2005-2023/-/wikis/Assignments/Assignment-2)

