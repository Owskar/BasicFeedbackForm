# Feedback App

A small SvelteKit app for collecting customer feedback: pick a rating from 1 to 10, write a comment, and see the review count and average rating update instantly.

![SvelteKit](https://img.shields.io/badge/SvelteKit-FF3E00?logo=svelte&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)

## Features

- Rating selector (1–10) and a comment box with live validation (minimum 10 characters)
- New feedback appears at the top of the list as soon as it is sent
- Delete any feedback item
- Review count and average rating recalculated reactively

## How it is built

The page keeps the feedback list in component state and passes it down to small reusable components in `src/lib/components/`:

| Component | Role |
|---|---|
| `FeedbackForm` | Rating + comment form; dispatches an `add-feedback` event |
| `FeedbackStats` | Review count and average rating |
| `FeedbackList` / `FeedbackItem` | Renders each review; dispatches `delete-feedback` |
| `Card`, `Button` | Shared UI building blocks |

## Run locally

```bash
git clone https://github.com/Owskar/BasicFeedbackForm.git
cd BasicFeedbackForm
npm install
npm run dev        # http://localhost:5173
```
