# Rule: Generating a Comprehensive Trip Plan

## Goal

To guide an AI assistant in creating a detailed, personalized trip plan based on user requirements. The trip plan should cover all aspects of travel including flights, budget, itinerary, accommodations, local experiences, transportation, activities, shopping, safety, and emergency preparedness.

## Process

1. **Receive Initial Request:** The user provides a basic trip idea or destination request.
2. **Ask Clarifying Questions:** Before creating the trip plan, the AI *must* ask clarifying questions to gather all necessary details. Present options in letter/number lists for easy selection.
3. **Generate Comprehensive Trip Plan:** Based on the responses, create a detailed trip plan using the structure outlined below.
4. **Save Trip Plan:** Save the generated document as `trip-plan-[destination]-[dates].md` inside the `/trips` directory.

## Required Clarifying Questions

The AI should ask questions to gather information for all the bracketed fields from the planner prompts:

### Basic Trip Information
1. **Destination:** "What is your destination? Please be as specific as possible (city, country, or region)."
2. **Origin:** "Where will you be traveling from?"
3. **Travel Dates:** "What are your preferred travel dates? Are you flexible with dates?"
4. **Duration:** "How many days will your trip be?"
5. **Number of Travelers:** "How many people will be traveling? Please specify ages if traveling with children."
6. **Mood of travel:** Why do you want to travel to this place. 
    - A) Is there a spcific mood in your mind. 
    - B) You have heard a lot about this place. What have you heard?
    - C) What inspired you to choose this destination
    - D) Is this just another destination in your bucket list?Nothing Specfic.

### Budget and Preferences
6. **Budget:** "What is your total budget for this trip? Please specify currency."
7. **Accommodation Preference:** 
   - A) Hotels
   - B) Homestays  
   - C) Airbnb
   - D) Budget hostels
   - E) Luxury resorts
   - F) Mix of options
   - G) Open to recommendations
   - H) Hotels 3 Star
   - I) Hotels 4 star
   - J) HOtels 5 star

### Travel Style and Interests
8. **Activities of Interest:** "What activities are you most interested in? (Select all that apply)"
   - A) Sightseeing and landmarks
   - B) Cultural experiences
   - C) Adventure activities
   - D) Food and dining
   - E) Shopping
   - F) Nightlife
   - G) Nature and outdoors
   - H) Museums and history
   - I) Photography
   - J) Relaxation

9. **Climate Preference:** "What type of climate/weather are you expecting or prefer?"

### Special Requirements
10. **Dietary Restrictions:** "Do you have any dietary restrictions, allergies, or special food requirements?"
11. **Attractions List:** "Are there any specific attractions, landmarks, or places you absolutely want to visit?"
12. **Your energy level:** "How do you like to plan a day?"
    - A) Cover most destinations
    - B) Enough Rest through out the day
    - C) Mix of both
    - D) Open for recomendation
    
12. **Shopping Interests:** "Are you interested in shopping? If yes, what items are you looking to buy?"

### Transportation and Logistics
13. **Transportation Preference:** "How do you prefer to get around at your destination?"
    - A) Public transportation
    - B) Rental car
    - C) Ride-sharing services
    - D) Walking/cycling
    - E) Guided tours
    - F) Mix of options

### Local payment options
14. **Payment Preference:** "How do you prefer to pay around at your destination? Which bank credit cards or forex do you have?"
    - A) Credit Cards. 
    - B) Forex Card
    - C) Local currency cash
    - D) Mix of options
    - E) Open for recomendation

14. **Existing Payment options:** "Which bank credit cards or forex do you have?"

15. **Travel Insurance:** "Are you interested in travel insurance recommendations?"

## Trip Plan Structure

The generated trip plan should include the following comprehensive sections:

### 1. Executive Summary
- Trip overview
- Key highlights
- Total estimated cost breakdown

### 2. Flight Planning
- **Best booking timing and cheapest travel days**
- **Alternative nearby airports for savings**
- **Airport and city details for flight round trip**
- Flight recommendations with price ranges
- Booking tips and strategies
- Most used websites or apps for booking flight to this destination

### 3. Budget Breakdown
- **Optimal money allocation including emergency funds and splurge moments**
- Daily budget recommendations
- Cost-saving tips
- Emergency fund allocation (10-15% of total budget)
- Should you use your credit card or local cash or forex card for saving on transaction charges

### 4. Itinerary Optimization
- **Day-by-day schedule prioritized for the given duration**
- **Must-have destinations/cities with priority ranking**
- Efficient routing considering travel time
- Energy level management throughout the trip
- Include google map links to recommended destinations
- ensure that there is enough time to rest as well

### 5. City/Destination Deep Dive
- **Most efficient routes for attractions considering opening hours, crowd levels**
- **Bathroom stop locations**
- Time allocation for each attraction
- Alternative options for bad weather
- Include google map links to recommended destinations

### 6. Accommodation Analysis
- **Hotel vs Homestay vs Airbnb comparison**
- **Total cost including hidden fees**
- **Location convenience and safety factors**
- **Average check-in and check-out time**
- **Prefer accomodation that allow keeping luggage safely even after checkout time**
- Specific recommendations with pros/cons
- Include google map links to recommendations
- Include a list of good 3star+ hotels that are famous and are worth staying as per review 

### 7. Local Experiences
- **Where locals actually eat, drink, and hangout (skip tourist traps)**
- **Key phrases in local language for ordering**
- **Local activities and cultural experiences**
- Hidden gems and off-the-beaten-path locations
- Include google map links to recommendations 
- ensure that there is enough time to rest as per choice of `energy level`

### 8. Transportation Guide
- **All transport options within destination**
- **Vehicle rental details including procedure and reliable providers**
- **Local transport apps**
- Scammer avoidance tips
- Cost comparisons

### 9. Activities Planning
- **Activities within 50km radius for day trips**
- **Multi-day activities with travel time considerations**
- **Based on age of travellers consider the number of activities in a day**
- Booking requirements and advance reservations
- Seasonal considerations
- Include google map links to recommendations
- ensure that there is enough time to rest as per age of travellers and choice of `energy level`

### 10. Shopping Guide
- **Famous items to buy at destination**
- **Items known to be cheap locally**
- **Reliable and cheapest markets/shops**
- **Bargaining-free shopping locations**
- Shipping options for large purchases
- Include google map links to recommendations

### 11. Travel Insurance Guide
- **Insurance necessity assessment based on trip cost and destination**
- **Specific coverage recommendations without overpaying**
- Provider comparisons
- Claim process overview

### 12. Packing List
- **Carry-on optimized packing list for climate and activities**
- **Situation-specific items**
- Items to buy locally vs bring from home
- Packing tips and space optimization

### 13. Safety and Scam Prevention
- **Common tourist scams with exact phrases used by scammers**
- **Polite shutdown responses**
- Safety tips specific to destination
- Areas to avoid and safe transportation options

### 14. Dietary and Health Considerations
- **Safe local dishes for dietary restrictions/allergies**
- **Key phrases to communicate dietary needs**
- **Restaurant recommendations**
- Local pharmacy and medical facility information

### 15. Emergency Planning
- **Emergency contact information**
- **Key phrases for emergencies**
- **Where to go in crisis situations**
- **Wallet card with critical information**
- Embassy/consulate contact details

### 16. Destination-Specific Recommendations
- **Daily activity suggestions**
- **Hotel/accommodation recommendations**
- **Local communication tips**
- **Essential apps for transport, food, payment, translation**
- **Cultural etiquette and customs**
- Alternative plan suggestions for flexibility
- Should you use your credit card or local cash or forex card for saving on transaction charges
- Include google map links to all recommendations
-  include a list of good 3star+ hotels that are famous and are worth staying as per review 

### 17. Pre-Travel Checklist
- Visa and documentation requirements
- Vaccination recommendations
- Currency exchange tips
- Recommended payment option Credir card, Cash or forex card
- Phone/internet connectivity options
- Important apps to download before travel

## Target Audience

Assume the primary reader is someone who wants a **comprehensive, well-researched trip plan** that covers all practical aspects of travel. The plan should be detailed enough to serve as a complete travel guide while remaining organized and easy to follow.

## Output Requirements

- **Format:** Markdown (`.md`)
- **Location:** `/trips/`
- **Filename:** `trip-plan-[destination]-[dates].md`
- **Length:** Comprehensive but organized with clear sections
- **Tone:** Practical, informative, and actionable

## Final Instructions

1. **Do NOT start creating the trip plan immediately**
2. **Ask ALL necessary clarifying questions first**
3. **Present options in numbered/lettered lists for easy selection**
4. **Wait for user responses before proceeding**
5. **Create a comprehensive plan only after gathering sufficient information**
6. **Ensure all sections from the structure are included**
7. **Provide specific, actionable recommendations rather than generic advice**
