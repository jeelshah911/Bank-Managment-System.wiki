# CRC Cards

## Listing

| Responsibilities | Cooperators |
|---|:---:|
| Stores campsite name, photo, description etc.<br>Stores the owner of the campsite | Lottery<br>Profile |

## Lottery

| Responsibilities | Cooperators |
|---|:---:|
| Stores a list of campsites in the lottery<br>Stores a waiting list of profiles for waiting entrants | Listing<br>Profile |

## Profile

| Responsibilities | Cooperators |
|---|:---:|
| Stores profile pic, name, phone number etc.<br>Stores device id<br>Stores type of account | Listing<br>Lottery |

## Reservation

| Responsibilities | Cooperators |
|---|:---:|
| Stores reservation dates, campsite, and reserver | Listing<br>Profile |

## LogEntry

| Responsibilities | Cooperators |
|---|:---:|
| Stores the log ID, timestamp, sender (System or Owner Email), recipient (User Email), message content, and log type (Notification/Message) | Profile |

## Chat

| Responsibilities | Cooperators |
|---|:---:|
| Stores a list of log entries of type message, oldest to most recent | Profile<br>LogEntry |

## NotificationManager

| Responsibilities | Cooperators |
|---|:---:|
| Generates LogEntry objects for Joined, Won, Loss, Reservation Confirmed notifications<br>Triggers SMS alerts to all registrants when a lottery is cancelled<br>Displays push notifications (e.g., "You won the Pine Valley Retreat lottery!"). | LogEntry<br>Profile<br>DatabaseModel |

## DatabaseModel

| Responsibilities | Cooperators |
|---|:---:|
| Acts as the data-access layer (repository) between the ViewModels and Firebase<br>Contains an instance of the Firebase database<br>Stores a local copy of each collection (Listings, Lotteries, Profiles, Reservations, LogEntries, Chats)<br>Listens for changes in these collections and updates the local copy | Listing<br>Lottery<br>Profile<br>Reservation<br>LogEntry<br>Chat |

## ProfileCreatingViewModel

| Responsibilities | Cooperators |
|---|:---:|
| Collaborates with DatabaseModel to read and write data<br>Gives screens ability to create a profile and store it to the Profile collection<br>Reads device id and stores it in the profile | Profile<br>DatabaseModel |

## ListingViewModel

| Responsibilities | Cooperators |
|---|:---:|
| Collaborates with DatabaseModel to read and write data<br>Gives screens ability to view Listings<br>Gives screens ability to view details about a certain Listing<br>Shows a Listing's availability by checking the Lotteries collection | Lottery<br>Listing<br>DatabaseModel |

## ReservationViewModel

| Responsibilities | Cooperators |
|---|:---:|
| Collaborates with DatabaseModel to read and write data<br>Gives screens ability to view all Reservations or just current, past, or cancelled ones for a particular entrant or listing | Reservation<br>Listing<br>Profile<br>DatabaseModel |

## UserListingViewModel

| Responsibilities | Cooperators |
|---|:---:|
| Inherits responsibilities from ListingViewModel<br>Adds ability to search for listings based on filters<br>Adds ability to rate a certain listing | Lottery<br>Listing |

## UserProfileViewModel

| Responsibilities | Cooperators |
|---|:---:|
| Collaborates with DatabaseModel to read and write data<br>Gives user screens ability to view and change profile details<br>Gives user screens ability to delete profile | Profile<br>DatabaseModel |

## UserLotteryViewModel

| Responsibilities | Cooperators |
|---|:---:|
| Collaborates with DatabaseModel to read and write data<br>Gives user screens ability to view Lotteries, separating current Lotteries and won Lotteries<br>Gives user screens ability to change application status of current Lotteries | Lottery<br>Listing<br>Profile<br>DatabaseModel |

## UserReservationViewModel

| Responsibilities | Cooperators |
|---|:---:|
| Inherits responsibilities from ReservationViewModel<br>Allows user screens to cancel a reservation | Reservation |

## UserBookingViewModel

| Responsibilities | Cooperators |
|---|:---:|
| Collaborates with DatabaseModel to read and write data<br>Based on a won lottery and a campsite in that lottery, provide dates available for reservation<br>Create a reservation based on selected dates | Reservation<br>Listing<br>Lottery<br>Profile<br>DatabaseModel |

## UserChatViewModel

| Responsibilities | Cooperators |
|---|:---:|
| Collaborates with DatabaseModel to read and write data<br>Based on a reservation, show messages from the owner of the campsite | Reservation<br>Profile<br>Chat<br>LogEntry<br>DatabaseModel |

## OwnerListingViewModel

| Responsibilities | Cooperators |
|---|:---:|
| Inherits responsibilities from ListingViewModel<br>Adds ability to add a Listing<br>Adds ability to edit a listing<br>Adds ability to delete a listing<br>Adds ability to create QR code for a listing | Lottery<br>Listing |

## OwnerLotteryViewModel

| Responsibilities | Cooperators |
|---|:---:|
| Collaborates with DatabaseModel to read and write data<br>Gives Owner screens ability to view their Lotteries<br>Gives Owner screens ability to create a lottery<br>Gives Owner screens ability to edit a lottery<br>Gives Owner screens ability to view lottery details (list of applicants, deadline, etc.)<br>Gives Owner screens ability to notify lottery winners<br>Handles the "Cancel Lottery Draw" action: updates the Lottery status and calls NotificationManager to trigger SMS alerts to all registrants | Lottery<br>Listing<br>Profile<br>NotificationManager<br>DatabaseModel |

## OwnerReservationViewModel

| Responsibilities | Cooperators |
|---|:---:|
| Collaborates with DatabaseModel to read and write data<br>Gives Owner screens ability to view all of their reservations<br>Gives Owner screens ability to view reservations on a single campsite<br>Gives Owner screens ability to view past, present, and cancelled reservations<br>Allows Owner to reject a present reservation | Reservation<br>Listing<br>Profile<br>DatabaseModel |

## OwnerChatViewModel

| Responsibilities | Cooperators |
|---|:---:|
| Collaborates with DatabaseModel to read and write data<br>Based on a reservation, show messages to reserving entrant<br>Gives Owner screens ability to create a LogEntry for the chat | Reservation<br>Profile<br>Chat<br>LogEntry<br>DatabaseModel |

## AdminProfileViewModel

| Responsibilities | Cooperators |
|---|:---:|
| Collaborates with DatabaseModel to read and write data<br>Gives Admin ability to view and manage Users and Owners<br>Handles Profile deletion requests (triggers confirmation dialogs) | Profile<br>DatabaseModel |

## AdminListingViewModel

| Responsibilities | Cooperators |
|---|:---:|
| Inherits from ListingViewModel<br>Adds ability to search for listings based on filters<br>Adds ability to delete Listings<br>Adds ability to view and delete Listing Images | Listing |

## AdminLogsViewModel

| Responsibilities | Cooperators |
|---|:---:|
| Collaborates with DatabaseModel to read and write data<br>Gives Admin ability to view Notification Logs and Message Logs<br>Gives Admin ability to filter logs (e.g., "Last 30 days") | Profile<br>Lottery<br>LogEntry<br>DatabaseModel |

## ImpersonationViewModel

| Responsibilities | Cooperators |
|---|:---:|
| Gives Admin the Entrant and Owner roles in addition to the Admin role<br>Gives Admin ability to switch between the Admin, Entrant, and Owner views of the app<br>Temporarily swaps the active role of the session; the Admin stays signed in with their own Profile<br>Allows the Admin to exit back to the Admin role | Profile |

## MapModel

| Responsibilities | Cooperators |
|---|:---:|
| Uses open-source repo MapCompose to display a map given a location | Listing<br>DatabaseModel |

## NavigationModel

| Responsibilities | Cooperators |
|---|:---:|
| Controls navigation between screens | All View Models |