# Screens

Wireframes for every screen at phone (375px) and desktop (1440px), with their key states. They're greyscale on purpose: they fix layout, content and behaviour, while colour and type come from the [foundations](https://github.com/season101/teammatch/tree/main/docs/design/foundations). Each image has a header with the screen's purpose, primary action and desktop keys.

- **Flows:** [flows.md](Design-User-Flows) shows how the screens connect.
- **Interactive board:** open [wireframes.html](https://github.com/season101/teammatch/blob/main/docs/design/screens/wireframes.html) in a browser (it works offline) to browse every screen with a Phone / Desktop toggle.
- **Building one:** find the screen below, open its image, then read the pattern listed next to it.

## Public
| # | Screen | Wireframe | Pattern |
|---|---|---|---|
| 1 | Landing | [01-landing.png](docs/design/screens/img/01-landing.png) | [feedback states](Pattern-Feedback-States#splash) (splash) |
| 2 | Sign in | [02-sign-in.png](docs/design/screens/img/02-sign-in.png) | [forms](Pattern-Forms) |
| 3 | Sign up | [03-sign-up.png](docs/design/screens/img/03-sign-up.png) | [forms](Pattern-Forms) |
| 4 | Verify email | [04-verify-email.png](docs/design/screens/img/04-verify-email.png) | [forms](Pattern-Forms) |

## Onboarding
| # | Screen | Wireframe | Pattern |
|---|---|---|---|
| 5 | Team rules | [05-team-rules.png](docs/design/screens/img/05-team-rules.png) | [forms](Pattern-Forms#onboarding-order) |
| 6 | Profile setup | [06-profile-setup.png](docs/design/screens/img/06-profile-setup.png) | [forms](Pattern-Forms#phone-vs-desktop) |
| 7 | First deck, coach marks | [07-first-deck-coach-marks.png](docs/design/screens/img/07-first-deck-coach-marks.png) | [swipe deck](Pattern-Swipe-Deck#first-visit) |

## Candidate
| # | Screen | Wireframe | Pattern |
|---|---|---|---|
| 8 | Discover deck | [08-discover-deck.png](docs/design/screens/img/08-discover-deck.png) | [swipe deck](Pattern-Swipe-Deck) |
| 9 | Role details | [09-role-details-expanded.png](docs/design/screens/img/09-role-details-expanded.png) | [swipe deck](Pattern-Swipe-Deck) |
| 10 | Apply with a note | [10-apply-with-a-note.png](docs/design/screens/img/10-apply-with-a-note.png) | [swipe deck](Pattern-Swipe-Deck#apply-with-a-note) |
| 11 | My applications | [11-my-applications.png](docs/design/screens/img/11-my-applications.png) | [feedback states](Pattern-Feedback-States#application-status-chips), [confirmations](Pattern-Confirmations) |
| 12 | Explore by vibe (later) | [12-explore-by-vibe.png](docs/design/screens/img/12-explore-by-vibe.png) | Not in the MVP; see [decisions](Design-Decisions) DD-13 |
| 13 | Browse and search projects | [13-browse-and-search-projects.png](docs/design/screens/img/13-browse-and-search-projects.png) | [navigation](Pattern-Navigation) |
| 14 | Project detail | [14-project-detail.png](docs/design/screens/img/14-project-detail.png) | |

## Owner
| # | Screen | Wireframe | Pattern |
|---|---|---|---|
| 15 | My projects | [15-my-projects.png](docs/design/screens/img/15-my-projects.png) | [navigation](Pattern-Navigation#desktop-nav-column-and-list-column) |
| 16 | Create or edit a project | [16-create-or-edit-a-project.png](docs/design/screens/img/16-create-or-edit-a-project.png) | [forms](Pattern-Forms#project-creation) |
| 17 | Review queue | [17-review-queue.png](docs/design/screens/img/17-review-queue.png) | [review queue](Pattern-Review-Queue) |
| 18 | Role filled toast | [18-role-filled-toast.png](docs/design/screens/img/18-role-filled-toast.png) | [feedback states](Pattern-Feedback-States#role-filled) |
| 19 | It's a Team! | [19-it-s-a-team-celebration.png](docs/design/screens/img/19-it-s-a-team-celebration.png) | [feedback states](Pattern-Feedback-States#its-a-team) |
| 20 | Delete role | [20-delete-unfillable-role-confirmation.png](docs/design/screens/img/20-delete-unfillable-role-confirmation.png) | [confirmations](Pattern-Confirmations) |

## Team
| # | Screen | Wireframe | Pattern |
|---|---|---|---|
| 21 | Teams list | [21-teams-list.png](docs/design/screens/img/21-teams-list.png) | [navigation](Pattern-Navigation) |
| 22 | Team chat | [22-team-chat.png](docs/design/screens/img/22-team-chat.png) | |
| 23 | Team page | [23-team-page.png](docs/design/screens/img/23-team-page.png) | |

## Me
| # | Screen | Wireframe | Pattern |
|---|---|---|---|
| 24 | Profile | [24-profile.png](docs/design/screens/img/24-profile.png) | [profile strength](Component-ProfileStrength), [forms](Pattern-Forms) |
| 25 | Settings | [25-settings.png](docs/design/screens/img/25-settings.png) | [navigation](Pattern-Navigation#desktop-nav-column-and-list-column), [confirmations](Pattern-Confirmations) |

## Commit flow (planned)
Full-colour mockups for [F4-10](Product-Backlog#f4-10-commit-to-one-offer-api) and [F4-11](Product-Backlog#f4-11-commit-to-one-offer-screens), unlike the greyscale wireframes above. Phone is 390px wide and desktop is 1280px. To build them, read the [commit flow](Pattern-Commit-Flow) guide.

| # | Screen | Phone | Desktop |
|---|---|---|---|
| 26 | Discover with offers | [dark](docs/design/screens/img/26-discover-offers-phone-dark.png), [light](docs/design/screens/img/26-discover-offers-phone-light.png) | [dark](docs/design/screens/img/26-discover-offers-desktop-dark.png), [light](docs/design/screens/img/26-discover-offers-desktop-light.png) |
| 27 | Offers list | [dark](docs/design/screens/img/27-offers-list-phone-dark.png), [light](docs/design/screens/img/27-offers-list-phone-light.png) | [dark](docs/design/screens/img/27-offers-list-desktop-dark.png), [light](docs/design/screens/img/27-offers-list-desktop-light.png) |
| 28 | Final confirm | [dark](docs/design/screens/img/28-final-confirm-phone-dark.png), [light](docs/design/screens/img/28-final-confirm-phone-light.png) | [dark](docs/design/screens/img/28-final-confirm-desktop-dark.png), [light](docs/design/screens/img/28-final-confirm-desktop-light.png) |
| 29 | Decline offer | [dark](docs/design/screens/img/29-decline-offer-phone-dark.png), [light](docs/design/screens/img/29-decline-offer-phone-light.png) | [dark](docs/design/screens/img/29-decline-offer-desktop-dark.png), [light](docs/design/screens/img/29-decline-offer-desktop-light.png) |
| 30 | Commit blocked | [dark](docs/design/screens/img/30-commit-blocked-phone-dark.png), [light](docs/design/screens/img/30-commit-blocked-phone-light.png) | [dark](docs/design/screens/img/30-commit-blocked-desktop-dark.png), [light](docs/design/screens/img/30-commit-blocked-desktop-light.png) |
| 31 | After committing | [dark](docs/design/screens/img/31-after-committing-phone-dark.png), [light](docs/design/screens/img/31-after-committing-phone-light.png) | [dark](docs/design/screens/img/31-after-committing-desktop-dark.png), [light](docs/design/screens/img/31-after-committing-desktop-light.png) |
| 32 | Deck closed | [dark](docs/design/screens/img/32-deck-closed-phone-dark.png), [light](docs/design/screens/img/32-deck-closed-phone-light.png) | [dark](docs/design/screens/img/32-deck-closed-desktop-dark.png), [light](docs/design/screens/img/32-deck-closed-desktop-light.png) |
| 33 | Offer sent (owner) | [dark](docs/design/screens/img/33-offer-sent-phone-dark.png), [light](docs/design/screens/img/33-offer-sent-phone-light.png) | [dark](docs/design/screens/img/33-offer-sent-desktop-dark.png), [light](docs/design/screens/img/33-offer-sent-desktop-light.png) |
| 34 | Candidate committed (owner) | [dark](docs/design/screens/img/34-candidate-committed-phone-dark.png), [light](docs/design/screens/img/34-candidate-committed-phone-light.png) | [dark](docs/design/screens/img/34-candidate-committed-desktop-dark.png), [light](docs/design/screens/img/34-candidate-committed-desktop-light.png) |

## Account paths (planned)
Full-colour phone mockups at 390px, in dark, for [F1-10](Product-Backlog#f1-10-reset-a-forgotten-password), [F1-12](Product-Backlog#f1-12-add-google-or-a-password-from-settings) and [F1-13](Product-Backlog#f1-13-offer-a-password-to-google-only-accounts-at-sign-in). They're the real pages with the planned parts added, so final wording and layout may change. The [interactive board](https://github.com/season101/teammatch/blob/main/docs/design/screens/wireframes.html) has greyscale wireframes of the same screens. To build them, read the [account paths](Pattern-Account-Paths) guide.

| # | Screen | Phone | Story |
|---|---|---|---|
| 35 | Forgot password? link | [dark](docs/design/screens/img/35-sign-in-forgot-link-phone-dark.png) | F1-10 |
| 36 | Forgot password | [dark](docs/design/screens/img/36-forgot-password-phone-dark.png) | F1-10 |
| 37 | Check your inbox | [dark](docs/design/screens/img/37-forgot-check-inbox-phone-dark.png) | F1-10 |
| 38 | Set a password | [dark](docs/design/screens/img/38-set-password-phone-dark.png) | F1-10 |
| 39 | Password saved | [dark](docs/design/screens/img/39-password-saved-phone-dark.png) | F1-10 |
| 40 | Link expired | [dark](docs/design/screens/img/40-reset-link-expired-phone-dark.png) | F1-10 |
| 41 | Google-only prompt | [dark](docs/design/screens/img/41-sign-in-google-prompt-phone-dark.png) | F1-13 |
| 42 | Ways to sign in, email account | [dark](docs/design/screens/img/42-settings-email-account-phone-dark.png) | F1-12 |
| 43 | Ways to sign in, Google account | [dark](docs/design/screens/img/43-settings-google-account-phone-dark.png) | F1-12 |
| 44 | Set a password in Settings | [dark](docs/design/screens/img/44-settings-set-password-phone-dark.png) | F1-12 |
| 45 | Both ways on | [dark](docs/design/screens/img/45-settings-both-on-phone-dark.png) | F1-12 |
| 46 | Can't connect that account | [dark](docs/design/screens/img/46-settings-connect-refused-phone-dark.png) | F1-12 |

## Deck details (planned)
Phone frames from the deck details proposal, in dark and light, for UI-06, [F3-13](Product-Backlog#f3-13-role-details-page), [F2-12](Product-Backlog#f2-12-repository-link-and-more-details-on-projects) and [F1-15 to F1-17](Product-Backlog#f1-15-github-and-linkedin-on-profiles). Each image shows the screen's states and its loading skeleton. Dashed purple outlines mark what's new, and the numbers match the notes beside the frames. The [interactive board](https://github.com/season101/teammatch/blob/main/docs/design/screens/wireframes.html) has greyscale phone and desktop wireframes of the same screens. To build them, read the [deck details](Pattern-Deck-Details) guide. Its seven decisions aren't agreed yet.

| # | Screen | Phone | Story |
|---|---|---|---|
| 47 | Discover deck, uniform card | [dark](docs/design/screens/img/47-deck-card-phone-dark.png), [light](docs/design/screens/img/47-deck-card-phone-light.png) | UI-06 |
| 48 | Role details page | [dark](docs/design/screens/img/48-role-details-phone-dark.png), [light](docs/design/screens/img/48-role-details-phone-light.png) | F3-13 |
| 49 | Project repository and more details | [dark](docs/design/screens/img/49-project-form-repo-phone-dark.png), [light](docs/design/screens/img/49-project-form-repo-phone-light.png) | F2-12 |
| 50 | Project page with the repository | [dark](docs/design/screens/img/50-project-page-repo-phone-dark.png), [light](docs/design/screens/img/50-project-page-repo-phone-light.png) | F2-12 |
| 51 | Profile links and resume | [dark](docs/design/screens/img/51-profile-links-resume-phone-dark.png), [light](docs/design/screens/img/51-profile-links-resume-phone-light.png) | F1-15, F1-16 |
| 52 | Review queue with links | [dark](docs/design/screens/img/52-review-links-phone-dark.png), [light](docs/design/screens/img/52-review-links-phone-light.png) | F1-15, F1-16 |
| 53 | Resume viewer | [dark](docs/design/screens/img/53-resume-viewer-phone-dark.png), [light](docs/design/screens/img/53-resume-viewer-phone-light.png) | F1-17 |

## When a wireframe and a doc disagree
The pattern and component docs win on behaviour and styling; the wireframe wins on layout and content. Fix whichever is wrong in your pull request, and say so in its description.

---

_Source: [docs/design/screens/README.md](https://github.com/season101/teammatch/blob/main/docs/design/screens/README.md). Edit it there: changes made in the wiki are overwritten on the next sync._
