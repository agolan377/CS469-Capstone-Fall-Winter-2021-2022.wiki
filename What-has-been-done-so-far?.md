The web application of the ticketing system has been done by the capstone team in **Spring-Summer 2021**. It supports event management, ticketing and donor management for the Portland Playhouse. 

## Major features:

1. Event Creation: Create new events, configure event details, ticket price and availability, and showtime information.
* Create new events: Admins can create an event with basic information such as title, description and images. An event can have multiple show times.
* Event management: Admins can archive events, and edit active events, and event availability
* Showtime configuration: Each show can be configured for date and time, seating capacity, change the ticket price and/or the admission type
2. Ticket Purchasing: View events, event details, select tickets, and checkout process.
* View all events: Customers can view all active events and click each to learn more about it.
* Purchase tickets: Users can select show time, number of tickets with the limit of seating capacity, read event details and add tickets to cart.
* Check out: Users can view order summary, add donation, enter their contact info, pay via credit card with the checkout process hosted on Stripe.
3. Doorlist: View a lit of ticket holders, and check-in ticket holders at the door.
* Admins can view the list of ticket holders, sorted by name or by the # of tickets.
* Admins can see who made a donation.
* Admins can marked customers as checked in
4. Additional features (not done yet):
* Tickets cancellation/refund: When an event is cancelled by admins, tickets need to be cancelled and refund back to customers. Can be done manually with Stripe but needs a report of transactions the needed refund.
* Add different ticket types: Admins cannot create new type of tickets, because the team was running out of time.
* Donations: Portland Playhouse needs to keep track of donors and their recurring donations.