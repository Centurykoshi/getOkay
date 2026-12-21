# getOkay

[Open getOkay](https://get-okay.vercel.app/) · [Try the typing screen](https://get-okay.vercel.app/Games)

getOkay brings three activities into one place: an AI conversation, a peace and mood area, and timed typing practice. You can start at the homepage and choose the activity you want rather than moving through them in order. It is a wellness app, not professional care or an emergency service.

## Choose an activity

![Public getOkay homepage with numbers pointing to sign-in and the three activity cards.](docs/images/getokay-home.jpg)

1. **Sign In / Sign Up:** use the account buttons in the upper right for your dashboard. **Start Your Journey** brings a new visitor to sign-up.
2. **AI Therapy Chat:** the left card opens the conversation area. Responses come from an AI, not a human therapist. Avoid entering sensitive details you do not want processed.
3. **Peace & Mood:** the middle card opens the space for reflecting on how you feel. It is separate from chat: use this card when you want the tracking interface rather than a conversation.
4. **Mindful Typing:** the right card opens the timed typing practice. This is the route shown below; it is not a general-purpose text editor.

## Set up a typing session

![Public typing screen with numbered arrows identifying duration choices, text style and the Generate Content button.](docs/images/getokay-typing.jpg)

1. **Pick a duration.** The choices are 15, 30, 60, 90 and 120 seconds. Choose a short interval to try the controls, or a longer interval for a sustained session.
2. **Choose the passage style.** **Story** and **Affirmation** describe the text you will type; they are independent of the timer length.
3. **Generate Content** requests the passage for the selected settings. On first opening the page, the center prompt is expected: there is no passage to type until content is generated. Once a passage is available, use it as the typing prompt.

Both images are real screenshots of signed-out public pages. They do not show account activity, personal conversations or mood entries.

## Run locally

Use Node.js 20.9 or newer, npm, and a development PostgreSQL database. Configure `DATABASE_URL` for that database, `BETTER_AUTH_SECRET` and `BETTER_AUTH_URL` for local authentication, and `GEMINI_API_KEY` for AI-backed features. Google sign-in uses your own `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`. Keep credentials in your local environment, not in the repository.

```bash
git clone https://github.com/Centurykoshi/getOkay.git
cd getOkay
npm install
# Set the environment variables for a development database, then:
npx prisma migrate deploy
npm run dev
```

Visit [localhost:3000](http://localhost:3000). The development and build scripts generate the Prisma client. See the [package scripts](package.json), [database schema](prisma/schema.prisma), and [typing components](src/components/TypingComponent) for implementation details.

## Contributing

Branch from the default branch, keep each change focused, and describe how the affected activity was verified when opening a pull request.
