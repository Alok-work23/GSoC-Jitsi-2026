# GSoC 2026 Final Report: Chat Moderation and Editing in Jitsi Meet
 
<table>
  <tr>
    <td><strong>Organization</strong></td>
    <td>Jitsi</td>
  </tr>
  <tr>
    <td><strong>Project Title</strong></td>
    <td><a href="https://github.com/jitsi/gsoc-ideas/blob/master/2026/chat-moderation-editing.md">Chat Moderation and Editing</a></td>
  </tr>
  <tr>
    <td><strong>Mentors</strong></td>
    <td><a href="https://github.com/mihhu">Mihaela Dumitru</a>, <a href="https://github.com/Calinteodor">Calin Chitu</a></td>
  </tr>
  <tr>
    <td><strong>Contributor</strong></td>
    <td><a href="https://github.com/Alok-work23"> Alok Raj </a></td>
  </tr>
  <tr>
    <td><strong>Project Repository</strong></td>
    <td>
      <a href="https://github.com/jitsi/jitsi-meet">jitsi-meet</a> and
      <a href="https://github.com/jitsi/lib-jitsi-meet">lib-jitsi-meet</a>
    </td>
  </tr>
</table>


## Abstract

During Google Summer of Code 2026, I worked on improving the chat experience and moderation capabilities of Jitsi Meet. The project focused on addressing missing functionality around message management, message discovery, and moderator controls.

Over the course of the project, I implemented six major features across `jitsi-meet`, `lib-jitsi-meet`, and the Prosody server infrastructure: **message editing, message retraction, moderator message deletion, message search, participant muting using shadow banning, and server-side validation for message retraction**.

The first four features have been implemented and tested, while the final two features are currently implemented and undergoing testing. Together, these changes provide users with greater control over their messages while giving moderators stronger tools for managing conversations during meetings.


## Project Overview

Chat is an important part of the Jitsi Meet experience, particularly in meetings where participants need to exchange information without interrupting the ongoing conversation.

Before this project, several common chat-management capabilities were missing or limited. Users could not easily modify or retract messages, moderators had limited control over inappropriate messages, and finding previous messages in longer conversations could be difficult.

The project aimed to improve these areas while maintaining compatibility with Jitsi Meet's existing messaging architecture.

The implementation required changes across the `jitsi-meet` and `lib-jitsi-meet` repositories.


## Project Goals

The main goals of the project were:

1. Add **message editing** for group and private chats.
2. Add **message retraction** for group and private chats.
3. Allow **moderators to delete messages**.
4. Provide **message search** on web and mobile.
5. Introduce **participant muting using shadow banning**.
6. Add **server-side validation for message retraction**.


## Contributions

| Feature | Repository | Pull Request | Status |
|---|---|---|---|
| **Message Editing** | `jitsi-meet` | [PR #17451](https://github.com/jitsi/jitsi-meet/pull/17451) | Approved |
| **Message Editing** | `lib-jitsi-meet` | [PR #3050](https://github.com/jitsi/lib-jitsi-meet/pull/3050) | Merged |
| **Message Editing** | `lib-jitsi-meet` | [PR #3078](https://github.com/jitsi/lib-jitsi-meet/pull/3078) | Merged |
| **Message Retraction** | `jitsi-meet` | [PR #17554](https://github.com/jitsi/jitsi-meet/pull/17554) | Approved |
| **Message Retraction** | `lib-jitsi-meet` | [PR #3059](https://github.com/jitsi/lib-jitsi-meet/pull/3059) | Merged |
| **Moderator Message Deletion** | `jitsi-meet` | [PR #17610](https://github.com/jitsi/jitsi-meet/pull/17610) | Review Required|
| **Moderator Message Deletion** | `lib-jitsi-meet` | [PR #3065](https://github.com/jitsi/lib-jitsi-meet/pull/3065) | Merged |
| **Message Search** | `jitsi-meet` | [PR #17644](https://github.com/jitsi/jitsi-meet/pull/17644) | Approved |
| **Chat Participant Muting (Shadow Ban)** | `jitsi-meet` | [PR #17743](https://github.com/jitsi/jitsi-meet/pull/17743) | Ongoing |
| **Chat Participant Muting (Shadow Ban)** | `lib-jitsi-meet` | [PR #3094](https://github.com/jitsi/lib-jitsi-meet/pull/3094) | Ongoing |
| **Server-Side Validation for Message Retraction** | `jitsi-meet` | [PR #17744](https://github.com/jitsi/jitsi-meet/pull/17744) | Ongoing |

---

## Challenges

One of the key challenges was handling race conditions during message editing. Since chat messages are synchronized in real time, multiple message state updates could arrive in an unexpected order. Ensuring that the edited message state remained consistent required careful handling of the message lifecycle and synchronization logic.

Another issue occurred while implementing moderator message deletion. Initially, after a moderator deleted a message, the message disappeared for the moderator but remained visible to other participants. Debugging this required tracing the message deletion flow across participants and ensuring that the deletion event was correctly propagated to everyone in the conversation.

Testing message search on mobile was another challenge. Since I did not have the same testing setup available for the mobile client, my mentor helped validate the implementation and personally tested the mobile functionality. This was especially useful for identifying and verifying behavior that could not be fully reproduced in my development environment.

Working through these issues helped me better understand Jitsi Meet's real-time messaging architecture, event synchronization, and the importance of testing features from the perspective of different participants and platforms.


## Impact

These improvements make Jitsi Meet's chat system more capable for both regular participants and meeting moderators.

For participants, editing, retraction, and search make conversations easier to manage and navigate. For moderators, message deletion and participant muting provide additional tools for handling unwanted or disruptive chat activity.

The server-side validation work also strengthens the reliability of moderation-sensitive operations by ensuring that important authorization decisions are not left entirely to the client.


## Development Journey and Learnings

Working on Jitsi Meet helped me understand how real-time messaging features work across the UI, messaging layer, and server. I learned how features such as editing, retraction, deletion, and moderation need to work consistently for different participants.

The project significantly improved my debugging skills, especially while solving issues such as race conditions in message editing and message synchronization problems.

Code reviews and mentor feedback helped me improve my implementation and understand better approaches to handling asynchronous and real-time code.
I also learned about permission and security checks, such as verifying whether a user is authorized to perform actions like message retraction.

As an additional skill, I gained practical experience with React Native while working on the mobile side of message search.

Regular discussions with my mentors and the Jitsi community helped me improve my communication skills and become more comfortable expressing my ideas and asking questions.

Overall, the project strengthened my understanding of real-time systems, debugging, security, communication, code reviews, and open-source development.


## Future Work

The immediate next step is to complete testing for:

- Participant muting using shadow banning.
- Server-side validation for message retraction.

Further improvements can include expanding test coverage, addressing edge cases identified during testing, and refining the features based on feedback from the Jitsi community and maintainers.


## Conclusion

Google Summer of Code 2026 provided an opportunity to contribute meaningful improvements to Jitsi Meet's chat and moderation experience.

The project resulted in six major feature implementations covering message management, message discovery, participant moderation, and server-side validation. Four features have been completed and tested, while two are currently undergoing testing.

Beyond the individual features, the project provided valuable experience in contributing to a large open-source communication platform and working across multiple layers of its architecture.


## Acknowledgements

I would like to sincerely thank my mentors, Mihaela Dumitru and Calin Chitu, for their continuous guidance, feedback, and support throughout the project. They were always available whenever I needed help, whether it was discussing an idea, solving a technical issue, or getting feedback on my work. We had a really good time working together, and I am genuinely grateful to have had mentors who were always ready to help and support me.

I am also grateful to the Jitsi community for providing such an open and welcoming environment for contribution, discussion, and collaboration.

Finally, I would like to thank Google Summer of Code for giving me the opportunity to contribute to open-source software, work with experienced mentors, and grow through real-world development.




