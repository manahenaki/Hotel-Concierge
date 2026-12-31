# Hotel Concierge

An agent for hotel guests, in English and Arabic. It answers questions about the hotel, estimates the cost of a stay, and sends the guest to reception when it cannot help.

It has two tools: `search_documents` searches the guest guide by meaning, and `calculate_stay_cost` calculates the cost for a room type and a number of nights. The final answer is JSON with `answer`, `language`, `sources` and `needs_person`.

**Team:** Afnan, Asmaa, Jomana

**In this repo:** `Al_Waha_Hotel_Agent.ipynb` (the agent and five test prompts) and `documents/guest-guide.txt` (the guest guide).

**Demo:** `Hotel_Concierge_Demo.ipynb` is the same agent with a simple chat page made with Gradio. Run all the cells, and the page opens under the last one.

**How to run it:** open the notebook in Google Colab, add your own key in Colab Secrets with the name `GEMINI_API_KEY`, and run the cells from top to bottom.

The hotel, its rules and its prices are invented sample data for a course project.
