# AI Care mobile app: functional specification

English translation of the team's 2022 functional design document. The Vietnamese original is in [functional-spec.vi.md](functional-spec.vi.md). The database behind these screens is in [database-schema.md](database-schema.md).

## Navigation

The app has four tabs.

| Tab | Contents |
|---|---|
| 1. Cameras | The cameras in the signed-in user's household. Tap a camera to watch it live. Buttons: **Add camera**, **Settings**. |
| 2. Handbook | A health-care blog. Users can post articles, like them and comment on them. |
| 3. Notifications | Past alerts. Each alert has an image, a description and a time. |
| 4. Profile | Personal information, general settings, emergency phone numbers, reminders, change password, help and feedback, about. |

## Scenarios

### 1. Watch a camera

- **Precondition:** the user is signed in.
- **Trigger:** the user taps a camera in the list on the Cameras tab.
- **Flow:**
  1. The user opens the Cameras tab.
  2. The system shows the connected cameras with name, preview image and note.
  3. The user taps the image or the name of a camera.
  4. The system shows the live video.
  5. The user taps Back to leave.

### 2. View an alert

- **Precondition:** the monitored person shows a health problem.
- **Trigger:** the user opens the Notifications tab, or taps the push notification.
- **Flow:**
  1. The monitored person has a health problem.
  2. The system detects the sign and sends a push notification to the phone.
  3. The user taps the notification.
  4. The system opens the Notifications tab with the new alert and the earlier ones. Each alert shows the image captured at detection time and a description, for example "Mr. Nguyen Van A fell / fainted at 9:00". Under it are three buttons: **Replay the event video**, **Watch live camera** and **Handle the situation**.
  5. The user taps **Replay the event video**, and the system plays the clip of the fall.
  6. The user goes back and taps **Watch live camera**, and the system shows the live view.
  7. The user sees that Mr. A is still on the floor.
  8. The user goes back and taps **Handle the situation**.
  9. The system shows the saved emergency numbers, numbers of medical and emergency centers, and first-aid instructions for a person who has fainted.
  10. The user taps the emergency center's number, and the system places the call.

### 3. Add a camera

- **Precondition:** the user is signed in.
- **Trigger:** the **Add camera** button on the Cameras tab.
- **Flow:**
  1. The user taps **Add camera**.
  2. The system shows a form: camera name, account, password, manufacturer, stream URL, camera information. Buttons: **Add camera**, **Cancel**.
  3. The user fills in the form and taps **Add camera**.
  4. The system confirms that the camera was added.

### 4. Write a post

- **Precondition:** the user is signed in.
- **Trigger:** the **+** button on the Handbook tab.
- **Flow:**
  1. The user enters a title.
  2. The user picks font size and style and writes the content.
  3. The user inserts images.
  4. Three buttons: **Cancel** clears the draft and goes back. **Save** keeps the draft and goes back. **Publish** shows "Your post has been published and is waiting for admin approval".

### 5. Add an emergency phone number

- **Precondition:** the user is signed in.
- **Trigger:** the **Add emergency number** button on the Profile tab.
- **Flow:**
  1. The user taps the button.
  2. The system shows a form: camera, name, phone number, description. Buttons: **Add**, **Cancel**.
  3. The user fills in the form and taps **Add**.
  4. The system confirms the number was added.

### 6. Create a reminder (for example: take medicine, exercise)

- **Precondition:** the user is signed in.
- **Trigger:** the **Create reminder** button on the Profile tab.
- **Flow:**
  1. The user taps **Create reminder**.
  2. The system shows a form: camera, time, repeat (every day, once, custom), reminder message. Buttons: **Add reminder**, **Cancel**.
  3. The user fills in the form and taps **Add reminder**.
  4. The system confirms the reminder was added. **Cancel** returns to the Profile tab.

### 7. Edit profile

- **Precondition:** the user is signed in.
- **Trigger:** the **Update profile** button on the Profile tab.
- **Flow:**
  1. The user taps **Update profile**.
  2. The system shows a form: name, date of birth, gender, phone number, email, address. Buttons: **Save**, **Cancel**.
  3. The user fills in the form and taps **Save**.
  4. The system shows "Profile updated".
