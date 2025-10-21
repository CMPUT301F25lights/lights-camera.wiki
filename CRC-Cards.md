[Back to Home](Home)

# CRC Cards


| N: User                                                                    |
|--------------------------------------------------------------------------- |
| R: Keep information about the user                                         |
| R: Sign up for events                                                      |
| R: Create and edit events                                                  |
| C: Events, Waiting List, Events List, Users, QR Code, Images               |

| N: Event                                                                   |
|--------------------------------------------------------------------------- |
| R: Keep information about the event                                        |
| R: Generate QR Code                                                        |
| R: Select people from waiting list when registration period ends           |
| C: User, Waiting List, Lotterize, Admin, Notification, QR Code, Images     |

| N: Admin                                                                   |
|--------------------------------------------------------------------------- |
| R: Browse events, profiles and images                                      |
| R: Remove events, profiles and images                                      |
| R: Review notification logs                                                |
| C: User, Event                                                             |

| N: Waiting List                                                            |
|--------------------------------------------------------------------------- |
| R: Keep track of users in waiting list                                     |
| R: Ensure limit isn't exceed                                               |
| R: Amount of people to be selected                                         |
| C: Lotterize, User                                                         |

| N: Events List                                                             |
|--------------------------------------------------------------------------- |
| R: Store all events created                                                |
| C: Events                                                                  |

| N: Lotterize                                                               |
|--------------------------------------------------------------------------- |
| R: Select at random people, a specific amount of people in the waiting list|
| C: Event, Waiting List, Notification                                       |

| N: Notification                                                            |
|--------------------------------------------------------------------------- |
| R: Store notification message                                              |
| C: User, Admin, Lotterize, Event                                           |

| N: Notification List                                                       |
|--------------------------------------------------------------------------- |
| R: Store list of all notifications received by a user                      |
| C: Notification                                                            |

| N: QR Code                                                                 |
|--------------------------------------------------------------------------- |
| R: Store QR Code link to event page                                        |
| C: Event, User                                                             |

| N: Poster                                                                  |
|--------------------------------------------------------------------------- |
| R: Store image of event Poster                                             |
| C: Event, User                                                             |
