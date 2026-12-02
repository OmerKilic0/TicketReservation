# Ticket Reservation

A Java console program for managing seat reservations on a single flight (`BA 98`) with 25 seats.

## Features

| Option | Action |
| --- | --- |
| 1 | Reserve a seat under a passenger name (the next free seat is used) |
| 2 | Cancel a reservation by name; the passengers behind it move up one seat |
| 3 | Check whether a passenger has a ticket and which seat it is |
| 4 | Show the flight number and the full seat list |
| 5 | Exit |

## Running

```bash
cd TicketReservation
javac -d out src/*.java
java -cp out Main
```

## Project structure

```
TicketReservation/src/
├── Main.java     # Console menu
└── Flight.java   # Seat list and reservation logic
```
