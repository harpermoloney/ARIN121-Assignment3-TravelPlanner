# ARIN121 Assignment 3 Travel Planner

This project extends my Assignment 2 travel planner with a menu and a conversation that helps travellers choose between two destinations.

## Existing features

- Day-by-day itineraries with morning, afternoon, and evening activities.
- Budget adjustments with cheaper alternatives and estimated savings.
- Indoor alternatives for bad weather while preserving unaffected days.
- Walking and public transit suggestions with estimated travel times and costs when reliable information is available.
- Clarification of ambiguous place names and redirection of requests unrelated to travel planning.

## Menu and new activity

The menu offers two activities:

1. **Create or update an itinerary.** Provide a destination and trip duration, along with any budget, interests, or travel preferences.
2. **Help me choose between two destinations.** Name two destinations and explain your priorities. The planner compares them, asks about a remaining concern, and uses your answer to refine its recommendation. Confirm a destination to finish, or keep discussing concerns.

Select an activity using its number, its name, or a request in your own words. A general request displays the menu. Ask for the menu again, switch activities, or say "stop" at any time. When switching, the planner carries forward relevant trip details and asks only for information it still needs.

## Using the prompt

1. Open Google AI Studio Playground and start a fresh conversation.
2. Copy the complete contents of system-prompt.md into System instructions.
3. Send "I need some help with travel" to display the menu, or make a clear activity request.
4. Answer the planner's questions until the selected activity is complete.

## Version history

The original Assignment 2 prompt is preserved on main in the commit "Preserve Assignment 2 starting prompt". The menu, new activity, and documentation are developed on conversational-features. After testing and reviewing the pull request, the completed changes will be merged into main.

## Limitations

The planner provides text-based travel advice. Prices, schedules, availability, and travel times can be uncertain or change, so travellers should verify them before making arrangements. The prompt does not itself provide live booking or real-time data access.
