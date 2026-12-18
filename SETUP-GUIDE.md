# Setup Guide - Airlines Management System

## Step 1: Create Objects
Go to Setup > Object Manager > Create > Custom Object

Create 3 Objects:
1. Flight
2. Passenger
3. Booking

## Step 2: Create Fields

### Flight Object Fields:
- Flight Name (Text)
- Source (Picklist: Bhopal, Delhi, Mumbai, Bangalore, Chennai)
- Destination (Picklist: Bhopal, Delhi, Mumbai, Bangalore, Chennai)
- Departure Date (Date/Time)
- Available Seats (Number)
- Price (Currency)

### Passenger Object Fields:
- Passenger Name (Text)
- Phone (Phone)
- Email (Email)
- Age (Number)
- Gender (Picklist)

### Booking Object Fields:
- Booking Number (Auto-Number: BK-{0001})
- Passenger Name (Lookup to Passenger)
- Flight (Lookup to Flight)
- Seats Booked (Number)
- Status (Picklist: Confirmed, Pending, Cancelled)
- Total Price (Formula - Currency)
  Formula: Seats_Booked__c * Flight__r.Price__c

## Step 3: Create Lightning App
Setup > App Manager > New Lightning App
Name: Airlines Management System
Add Tabs: Flights, Passengers, Bookings

## Step 4: Test the App
1. Create Flight: AI-101, Bhopal -> Delhi, Price 2500
2. Create Passenger: Priyam Nayak
3. Create Booking: Select Passenger + Flight, Seats 2, Status Confirmed
4. Result: Total Price should show Rs. 5000.00 automatically

## Future Enhancements
- Flow to reduce Available Seats after Booking
- Validation Rule: Seats Booked cannot be more than Available Seats
- Reports & Dashboards for Bookings
- Email Alert on Booking Confirmation
