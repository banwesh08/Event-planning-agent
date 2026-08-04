# Install the Google GenAI Python library required to connect with Gemini API
!pip install -q google-genai

# Import the Google GenAI client library
from google import genai

# Import Google Colab userdata module to securely access stored secrets
from google.colab import userdata


# Retrieve the Gemini API key stored in Google Colab secrets
api_key = userdata.get("geminikey-2")

# Create a Gemini API client using the retrieved API key
client = genai.Client(api_key=api_key)

# Display a message to confirm successful API connection
print("Gemini API Connected Successfully!")


# Function to generate a complete event plan using Gemini AI
def event_planner(event_type, guests, budget, location, event_date):

    # Create a detailed prompt containing all event requirements
    prompt = f"""
You are an expert Event Planning Agent.

Prepare a complete event plan.

Event Type: {event_type}
Expected Guests: {guests}
Budget: {budget}
Location: {location}
Event Date: {event_date}

Generate a detailed report containing:

Event Overview
Venue Planning
Budget Breakdown
Invitation Management
Equipment Requirements
Food & Catering Suggestions
Decoration Ideas
Timeline Before Event
Complete Checklist
Tips for a Successful Event

Make the response neat using headings and bullet points.
"""

    # Send the prompt to Gemini AI model and generate event plan
    response = client.models.generate_content(
        model="gemini-3.5-flash",
        contents=prompt
    )

    # Return the generated text response containing the event plan
    return response.text


# Take event details as input from the user
event_type = input("Enter Event Type: ")
guests = input("Enter Number of Guests: ")
budget = input("Enter Budget: ")
location = input("Enter Location: ")
event_date = input("Enter Event Date: ")


# Call the event planner function with user-provided details
plan = event_planner(
    event_type,
    guests,
    budget,
    location,
    event_date
)


# Display a formatted title for the generated report
print("\n" + "=" * 70)
print("               EVENT PLANNING REPORT")
print("=" * 70)


# Print the AI-generated event planning report
print(plan)



OUTPUT:


               EVENT PLANNING REPORT

# EVENT PLAN: 2026 BIRTHDAY CELEBRATION
**Location:** Gooty, Andhra Pradesh, India  
**Date:** Tuesday, July 7, 2026  
**Guest Count:** 120 Guests  
**Budget:** ₹25,000 INR  

---

## 1. Event Overview
* **Celebration Type:** Warm, community-focused milestone Birthday Celebration.
* **Date & Timing:** Tuesday, July 7, 2026 | 6:30 PM to 9:30 PM (Evening slot chosen as it is a weekday, allowing guests to attend post-work/school).
* **Theme:** *Vibrant Marigold & Gold* (A beautiful, traditional South Indian aesthetic that is highly elegant, locally sourceable, and cost-effective).
* **Objective:** To host a memorable gathering of 120 close friends and family members within a strict budget of ₹25,000 INR, leveraging local resources in Gooty.

---

## 2. Venue Planning
Given the budget of ₹25,000 for 120 guests, renting a premium commercial AC function hall is not viable. We will utilize cost-effective local venues in Gooty.

* **Primary Venue Recommendation:** 
  * **Option A:** A spacious ancestral home backyard/rooftop (Cost: ₹0).
  * **Option B:** A local community center hall or small non-AC marriage hall (Kalyana Mandapam) in Gooty (Estimated rent: ₹3,500).
* **Venue Layout:**
  * **Entrance:** Welcoming archway.
  * **Main Stage:** A simple elevated platform with a decorated backdrop for cake cutting and photos.
  * **Seating Area:** 100-120 plastic chairs arranged in a semi-circle facing the stage.
  * **Dining Area:** A designated buffet section on the side/rear of the venue to prevent crowding.

---

## 3. Budget Breakdown (Total: ₹25,000 INR)
To maximize value, the budget is strictly allocated with a heavy focus on food, which is the most critical element of a local celebration.

| Category | Description | Estimated Cost (INR) |
| :--- | :--- | :--- |
| **Venue Rental** | Local non-AC community hall / private space | ₹3,500 |
| **Catering** | Traditional South Indian Veg Buffet (120 plates x ₹125) | ₹15,000 |
| **Decorations** | DIY/Local florist (Marigold garlands + yellow & white balloons) | ₹2,500 |
| **Birthday Cake** | 3 kg customized cake from a local Gooty bakery | ₹1,500 |
| **Audio & Lights** | Local sound system (PA system, mic, and basic lighting) | ₹1,200 |
| **Invitations** | Digital-only (Designed on Canva, sent via WhatsApp) | ₹0 (Free) |
| **Photography** | Family friend or local hobbyist photographer | ₹1,000 |
| **Contingency** | Miscellaneous emergency expenses | ₹800 |
| **TOTAL** | | **₹25,000** |

---

## 4. Invitation Management
With a tight budget, 100% of the invitation strategy will be digital.

* **Design:** A customized digital invitation card designed using free templates on Canva. The design will feature the "Marigold & Gold" theme.
* **Distribution:** Sent via WhatsApp and email 4 weeks prior to the event.
* **RSVP Tracking:** 
  * A dedicated WhatsApp group or a Google Sheet link sent to close family heads to confirm their attendance by June 20, 2026.
  * *Target RSVP limit:* Strictly capped at 120 guests to avoid food wastage or budget overruns.

---

## 5. Equipment Requirements
Most of these items will be bundled with the venue rental or sourced locally in Gooty.

* **Furniture:** 120 plastic chairs (with covers if possible within budget), 1 cake cutting table, and 4 long buffet tables.
* **Audio/Visual:** 2 local PA speakers, 1 cordless microphone, and an AUX/Bluetooth receiver connected to a mobile phone for the playlist.
* **Power & Climate Control:** 
  * 4-6 large pedestal fans (essential for July weather in Gooty).
  * Direct line connection to a local generator backup (critical due to power fluctuations).
* **Lighting:** Warm LED floodlights for the stage and string fairy lights for the dining area.

---

## 6. Food & Catering Suggestions
A delicious, traditional South Indian vegetarian menu is highly satisfying, universally liked, and fits perfectly into the ₹125 per plate budget.

* **Welcome Drink:** *Nannari Sarbath* or spiced buttermilk (highly refreshing for July).
* **Main Course (Traditional Andhra Style):**
  * Plain Rice
  * Traditional Pappu (Dal) with ghee
  * **Gooty Vankaya Curry** (Baby eggplant curry—a local specialty that guests will love!)
  * Tomato Sambar / Rasam
  * Papad & Mango Pickle
  * Fresh Curd
* **Dessert:** Hot *Semiya Payasam* (Vermicelli Kheer) or *Double Ka Meetha*.
* **Drinking Water:** 20-liter mineral water cans with disposable paper cups (eco-friendly and budget-friendly).

---

## 7. Decoration Ideas (Theme: Traditional Marigold)
Elegant decorations do not need to be expensive. By using local materials, we can achieve a premium look.

* **Stage Backdrop:** 
  * A simple frame draped with white cotton bedsheets/curtains.
  * Vertical strings of orange and yellow marigold flowers (*Banthipoolu*) sourced from the local Gooty market.
  * Warm fairy lights woven through the flower strings.
* **Photo Booth / Entrance:** 
  * A neat archway decorated with yellow and white balloons.
  * A chalkboard sign welcoming guests: *"Welcome to [Name]'s Birthday Celebration!"*
* **Table Decor:** Simple brass bowls (*Urli*) filled with water and floating marigold petals placed on the cake table.

---

## 8. Timeline Before Event (Count Down to July 7, 2026)

### 3 Months Before (April 2026)
* [ ] Finalize the exact guest list (Target: 120 guests).
* [ ] Inspect and book the local venue/hall in Gooty.

### 2 Months Before (May 2026)
* [ ] Book the local caterer and finalize the menu (confirm the ₹125 per plate pricing).
* [ ] Design the digital invitation card on Canva.

### 1 Month Before (June 2026)
* [ ] Send out digital invitations via WhatsApp.
* [ ] Book the sound system, table/chair rental, and local decorator.

### 2 Weeks Before (June 23, 2026)
* [ ] Order the 3 kg birthday cake from a local bakery.
* [ ] Follow up on RSVPs to ensure the guest count does not exceed 120.
* [ ] Curate a celebratory music playlist on Spotify/YouTube Music.

### 1 Week Before (June 30, 2026)
* [ ] Reconfirm bookings with the caterer, decorator, and sound system coordinator.
* [ ] Purchase clothes/outfit for the birthday host.

### Day Before (July 6, 2026)
* [ ] Visit the venue to supervise the basic setup of tables, chairs, and lighting.
* [ ] Purchase fresh marigold flowers from the local market.

### Event Day: Run-Sheet (July 7, 2026)
* **3:00 PM:** Decorator begins stage setup and balloon decoration.
* **5:00 PM:** Caterer arrives and sets up the buffet tables; Sound system is tested.
* **6:00 PM:** Birthday host arrives at the venue; background music starts playing.
* **6:30 PM:** Guests begin to arrive; Welcome drinks are served.
* **7:30 PM:** Cake cutting ceremony on the main stage, followed by photos.
* **8:00 PM:** Dinner buffet is opened.
* **9:30 PM:** Vote of thanks, guest departure, and venue cleanup.

---

## 9. Complete Checklist

### Venue & Setup
* [ ] Venue booked and deposit paid.
* [ ] 120 chairs and 5 tables delivered and arranged.
* [ ] Pedestal fans installed and checked.
* [ ] Power backup/generator confirmed.

### Food & Beverage
* [ ] Caterer confirmed for 120 plates.
* [ ] Drinking water cans and paper cups arranged.
* [ ] Cake ordered and delivery/pickup scheduled for 5:00 PM on July 7.

### Entertainment & Decor
* [ ] Playlist ready on mobile phone.
* [ ] Sound system and 1 mic checked.
* [ ] Marigold flowers and balloons purchased/installed.
* [ ] Photographer confirmed.

---

## 10. Tips for a Successful Event in Gooty
1. **Embrace the Local Specialty:** Serving *Gooty Vankaya Curry* adds a proud local touch that will delight guests and cost less than standard paneer dishes.
2. **Secure a Power Backup:** Power outages can happen in Gooty. Always ensure the venue has a functioning generator or a strong inverter backup for the sound system and fans.
3. **Keep It Simple & Personal:** With a ₹25,000 budget, focus your spending on good food and a clean venue rather than expensive party favors (return gifts). Warm hospitality and great food are what guests remember most!
