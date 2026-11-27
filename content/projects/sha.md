# SHA - Student Housing Archive

Student Housing Archive is a community-driven housing marketplace for university students in Mutare, Zimbabwe.

## Architecture and technology

The repository identifies Next.js 14 as the application framework, MongoDB Atlas for data, AWS Amplify for deployment, MEGA for storage, and Ably Realtime for inbox delivery. The project also uses NextAuth for authentication.

## Documented MVP features

- Public rental listings and student and landlord registration.
- Listing applications, inbox messaging, and notifications.
- Student forum and administrative listing and service-provider workflows.

The README describes the project as an MVP. The forum is student-only; listings cannot be edited after submission; and bulk admin actions are unavailable in v1.0. Inbox delivery falls back to manual refresh if Ably is not configured.

## Status and verification

The repository documentation describes MVP behavior and includes end-to-end coverage for key account, listing, application, forum, messaging, and notification flows. The supplied live URL timed out during inspection, so the current deployment and runtime behavior could not be verified.

## Links

- [Open the supplied application URL](https://sha.alvinphiri.online)
- [SHA source repository](https://github.com/Shadow-Layer/SHA)
- [Repository README](https://github.com/Shadow-Layer/SHA/blob/main/README.md)
