# GSoC 2026 Final Report: Chat Moderation and Editing in Jitsi Meet
 
**Organization:** Jitsi
**Project Title:** Chat Moderation and Editing  
**Mentors:** Mihaela Dumitru, Calin
**Contributor:** Alok Raj
**Project Repository:**  

---

## Abstract

During Google Summer of Code 2026, I worked on improving the chat experience and moderation capabilities of Jitsi Meet. The project focused on addressing missing functionality around message management, message discovery, and moderator controls.

Over the course of the project, I implemented six major features across `jitsi-meet`, `lib-jitsi-meet`, and the Prosody server infrastructure: **message editing, message retraction, moderator message deletion, message search, participant muting using shadow banning, and server-side validation for message retraction**.

The first four features have been implemented and tested, while the final two features are currently implemented and undergoing testing. Together, these changes provide users with greater control over their messages while giving moderators stronger tools for managing conversations during meetings.

---

## Project Overview

Chat is an important part of the Jitsi Meet experience, particularly in meetings where participants need to exchange information without interrupting the ongoing conversation.

Before this project, several common chat-management capabilities were missing or limited. Users could not easily modify or retract messages, moderators had limited control over inappropriate messages, and finding previous messages in longer conversations could be difficult.

The project aimed to improve these areas while maintaining compatibility with Jitsi Meet's existing messaging architecture.

The implementation required changes across the `jitsi-meet` and `lib-jitsi-meet` repositories.

---

## Project Goals

The main goals of the project were:

1. Add **message editing** for group and private chats.
2. Add **message retraction** for group and private chats.
3. Allow **moderators to delete messages**.
4. Provide **message search** on web and mobile.
5. Introduce **participant muting using shadow banning**.
6. Add **server-side validation for message retraction**.

---

## Implementation

### 1. Message Editing

Message editing allows users to modify messages after they have been sent.

The feature was implemented for both **group and private chats**, with changes across `jitsi-meet` and `lib-jitsi-meet` to support the message lifecycle and synchronization.

**Status:** ✅ Completed and tested

---

### 2. Message Retraction

Message retraction allows users to remove messages they have previously sent.

The functionality was implemented for both **group and private chats**, requiring changes to the client-side chat experience as well as the underlying messaging functionality.

**Repositories:**

- `jitsi-meet`
- `lib-jitsi-meet`

**Status:** ✅ Completed and tested

---

### 3. Moderator Message Deletion

Moderator message deletion introduces a dedicated moderation capability that allows authorized moderators to remove messages when necessary.

The feature integrates with the existing Jitsi Meet chat and messaging infrastructure and distinguishes moderator actions from regular user message operations.

**Repositories:**

- `jitsi-meet`
- `lib-jitsi-meet`

**Status:** ✅ Completed and tested

---

### 4. Message Search

Message search makes it easier to find relevant messages in longer conversations.

The feature was implemented for both **web and mobile Jitsi Meet**, allowing users to search through available chat messages instead of manually navigating through the conversation.

**Repository:**

- `jitsi-meet`

**Status:** ✅ Completed and tested

---

### 5. Chat Participant Muting Using Shadow Ban

The project also introduced participant muting through a **shadow-ban mechanism**.

With this approach, a muted participant can continue interacting with the chat from their own perspective, while their messages are prevented from being delivered to other participants.

This provides moderators with a less disruptive way to control unwanted chat activity without necessarily removing the participant from the meeting.

**Repositories:**

- `jitsi-meet`
- `lib-jitsi-meet`

**Status:** 🚧 Implemented — testing ongoing

---

### 6. Server-Side Validation for Message Retraction

Message retraction also requires server-side validation to ensure that clients cannot bypass authorization or moderation rules.

For this purpose, I implemented server-side validation using a **Prosody module**. This moves an important part of the validation process to the server and provides a stronger security boundary for message retraction.

**Repository / Component:**

- `jitsi-meet`
- Prosody module

**Status:** 🚧 Implemented — testing ongoing

---

## Contributions

The project involved contributions across multiple parts of the Jitsi ecosystem.

| Component | Contribution |
|---|---|
| `jitsi-meet` | Chat UI, editing, retraction, moderator deletion, search, participant muting |
| `lib-jitsi-meet` | Messaging functionality and integration for editing, retraction, deletion and muting |
| Prosody | Server-side validation for message retraction |

Detailed pull requests and implementation references will be listed here:

- **Message Editing:** [PR link]
- **Message Retraction:** [PR link]
- **Moderator Message Deletion:** [PR link]
- **Message Search:** [PR link]
- **Participant Muting:** [PR link]
- **Server-Side Retraction Validation:** [PR link]

---

## Challenges

One of the main challenges was implementing new chat functionality without disrupting Jitsi Meet's existing real-time messaging behavior.

The features required coordination between multiple layers of the system. A change in the user interface alone was not sufficient; the corresponding messaging behavior and, for moderation-sensitive operations, server-side handling also needed to be considered.

Another important challenge was ensuring that moderation functionality could not depend solely on client-side restrictions. This led to the implementation of server-side validation for message retraction through Prosody.

Testing these features across different chat scenarios also required careful consideration of group chats, private chats, moderators, regular participants, and message synchronization.

---

## Key Achievements

The project resulted in several significant improvements to Jitsi Meet's chat system:

- **Message editing** provides users with greater control over messages they have already sent.
- **Message retraction** allows users to remove their own messages from conversations.
- **Moderator deletion** provides moderators with stronger control over chat content.
- **Message search** improves usability when navigating longer conversations.
- **Shadow-ban based muting** provides a flexible moderation mechanism for controlling participant messages.
- **Server-side validation** strengthens the authorization and security of message retraction.

Four of the six major features have been completed and tested, with the remaining two currently in the testing phase.

---

## Impact

These improvements make Jitsi Meet's chat system more capable for both regular participants and meeting moderators.

For participants, editing, retraction, and search make conversations easier to manage and navigate. For moderators, message deletion and participant muting provide additional tools for handling unwanted or disruptive chat activity.

The server-side validation work also strengthens the reliability of moderation-sensitive operations by ensuring that important authorization decisions are not left entirely to the client.

---

## Development Journey and Learnings

Working on Jitsi Meet provided an opportunity to work on a large, mature open-source codebase and understand how its different components interact.

Throughout the project, I gained practical experience working with the Jitsi Meet frontend, `lib-jitsi-meet`, real-time messaging flows, and Prosody modules.

A major learning from the project was understanding how a seemingly simple user-facing feature can require changes across multiple layers of a real-time communication system.

The project also strengthened my skills in debugging existing code, understanding unfamiliar codebases, designing changes that fit existing architecture, testing edge cases, and communicating technical decisions through code reviews and discussions with mentors and the Jitsi community.

---

## Future Work

The immediate next step is to complete testing for:

- Participant muting using shadow banning.
- Server-side validation for message retraction.

Further improvements can include expanding test coverage, addressing edge cases identified during testing, and refining the features based on feedback from the Jitsi community and maintainers.

---

## Conclusion

Google Summer of Code 2026 provided an opportunity to contribute meaningful improvements to Jitsi Meet's chat and moderation experience.

The project resulted in six major feature implementations covering message management, message discovery, participant moderation, and server-side validation. Four features have been completed and tested, while two are currently undergoing testing.

Beyond the individual features, the project provided valuable experience in contributing to a large open-source communication platform and working across multiple layers of its architecture.

---

## Acknowledgements

I would like to sincerely thank my mentors, **Mihaela Dumitru** and **Calin**, for their continuous guidance, feedback, and support throughout the project.

I am grateful to the **Jitsi community** for providing an open and welcoming environment for contribution, discussion, and collaboration.

Finally, I would like to thank **Google Summer of Code** for providing this opportunity to contribute to open-source software, work with experienced mentors, and grow through real-world development.

---

## Links

- **Project Repository:** [Add link]
- **Jitsi Meet:** [Add link]
- **lib-jitsi-meet:** [Add link]
- **Project Proposal:** [Add link]
- **Pull Requests:** [Add links]
- **Demo / Screenshots:** [Add links]


