# Barista Bean — Coffee Ordering Assistant

Barista Bean is a browser-based coffee ordering demo built with HTML, CSS, and JavaScript. Users can create an order by typing, using suggestion buttons, or speaking through their microphone.

This project is a demonstration. It does not submit real orders or process payments.

## Requirements

- Google Chrome or Microsoft Edge for voice features
- A microphone for voice input
- Visual Studio Code with the Live Server extension recommended for running locally

Voice recognition availability depends on the browser and may require an internet connection.

## Project Files

Keep these files together in the same folder:

```text
Coffee-Order-UXProject/
├── index.html
├── style.css
├── interface.js
├── conversation.js
├── voice.js
└── README.md
```

- `index.html`: Page structure
- `style.css`: Styling, responsive layout, and themes
- `interface.js`: Chat interface, controls, and order summary
- `conversation.js`: Ordering questions, validation, corrections, and pricing
- `voice.js`: Speech recognition and spoken responses

## How to Run

### Recommended: VS Code Live Server

1. Download the repository using **Code → Download ZIP**, then extract it.
   Alternatively, clone it:

   ```bash
   git clone https://github.com/ASahil10/Coffee-Order-UXProject.git
   ```

2. Open Visual Studio Code.
3. Select **File → Open Folder** and open the folder containing `index.html`.
4. Open the Extensions panel using **Ctrl + Shift + X**.
5. Install **Live Server** by Ritwick Dey.
6. Right-click `index.html` and select **Open with Live Server**.
7. Open the local address in Chrome or Edge if a different browser launches.
8. Allow microphone access when prompted if you want to use voice input.

No build command, package installation, API key, or database setup is required for this version.

### Alternative: Open Directly

Double-click `index.html` to open the website in a browser.

The interface can be viewed this way, but microphone features may behave differently when opened as a local file. Use Live Server if voice input does not work.

## How to Use

1. Choose a drink.
2. Select the size, milk, temperature, and extras.
3. Enter a quantity.
4. Choose a pickup time.
5. Select Cash, Debit, or Credit.
6. Review the order summary and estimated total.
7. Confirm the order.

Answer using the displayed suggestion buttons, the text field, or the microphone.

### Voice Input

1. Click the microphone button.
2. Speak your answer clearly.
3. If **Review voice** is enabled, check the recognized text.
4. Edit the text or try again if necessary, then press **Send**.

Text input and suggestion buttons remain available as alternatives to voice.

### Changing an Answer

- Click **Change** beside an answered item to edit that field directly.
- Alternatively, click **Change an answer**, then choose the field.
- Submit the replacement answer.
- The summary and estimated total update to reflect the change.

### Other Controls

- **Pause / Resume:** Pause or resume the conversation.
- **Start over:** Clear the current order after confirming the restart.
- **Spoken replies:** Turn spoken responses on or off.
- **Review voice:** Enable or disable transcript review before submission.
- **A− / A+:** Adjust the text size.
- **Dark mode / Light mode:** Switch the interface theme.

## Example Test Order

Use the following choices to test a complete order:

```text
Drink: Latte
Size: Medium
Milk: Oat
Temperature: Iced
Extras: None
Quantity: 1
Pickup: 10 minutes
Payment: Debit
```

The estimated total for this order is **$5.75 CAD**.

To test error recovery, enter `Extra large` when asked for a size. Bean should repeat the question and display the valid size choices.

To test corrections, change the size from Medium to Large. The estimated total should become **$6.25 CAD**.

## Troubleshooting

### Microphone does not work

- Use Chrome or Edge.
- Check that the browser has permission to access your microphone.
- Check your computer's microphone settings.
- Run the project through Live Server.
- Use text input or suggestion buttons if speech recognition is unavailable.

### Spoken replies cannot be heard

- Check your computer and browser volume.
- Make sure the browser tab is not muted.
- Make sure **Spoken replies** is enabled.

### Changes are not appearing

- Save the edited files.
- Refresh the browser using **Ctrl + F5**.
- Make sure you are running the correct project folder.

### Page styling or controls are missing

Make sure all project files are in the same folder and their names match the references in `index.html`.

## Figma Prototype

[Open the Barista Bean Figma prototype](https://www.figma.com/design/UDF9ebNyXrAZuEZzlT5DBE)

The Figma prototype demonstrates selected screen flows and simulated interaction states. The coded website provides actual text input and browser-supported voice features.

## Limitations

- Speech recognition accuracy can be affected by background noise and unclear speech.
- Voice features depend on browser support and permissions.
- The assistant follows predefined questions and validation rules rather than interpreting unrestricted conversational orders.
- No real orders, payments, or card details are collected.
