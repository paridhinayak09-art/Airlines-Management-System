# ✈️ Airlines Management System - Salesforce

A complete Airlines Management System built on Salesforce. Create Flights, add Passengers, create Bookings, and the Total Price is calculated automatically.

## 🚀 Features
- Flight Creation with Source, Destination, Date, Seats & Price
- Passenger Management
- Booking with Auto-Number (BK-0001)
- Total Price Auto-Calculated - Seats Booked x Flight Price
- Booking Status - Confirmed / Pending / Cancelled

## 🛠️ Objects & Fields

### 1. Flight Object
- Flight Name - Text (Ex: AI-101)
- Source - Picklist (Bhopal, Delhi, Mumbai, etc.)
- Destination - Picklist
- Departure Date - Date/Time
- Available Seats - Number (100)
- Price - Currency (2500)

### 2. Passenger Object
- Passenger Name - Text
- Phone, Email, Age, Gender

### 3. Booking Object
- Booking Number - Auto-Number (BK-{0001})
- Passenger Name - Lookup (Passenger)
- Flight - Lookup (Flight)
- Seats Booked - Number (2)
- Status - Picklist (Confirmed / Pending / Cancelled)
- Total Price - Formula (Currency)
  Formula: Seats_Booked__c * Flight__r.Price__c

## ✅ Tested Example
- Flight: AI-101 | Bhopal -> Delhi | Price: ₹2500
- Passenger: Priyam Nayak
- Booking: BK-0001 | Seats: 2 | Status: Confirmed
- Total Price: ₹5000.00

## 🔧 Tech Stack
- Salesforce CRM
- Custom Objects
- Lookup Relationships
- Formula Fields
- Auto-Number
- Lightning App Builder

## 👤 Created By
Paridhi Nayak
