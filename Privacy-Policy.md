The application does not store private information. The following data is retained to enable its functionality:
- The user ID to which a modmail thread belongs. It will be deleted once the server moderators delete the modmail thread.
- A list of user IDs that are blocked from using the system. They can be removed by the server moderators via `/blocklist remove @user`.
- A list of moderator IDs that will be notified upon a new modmail. They can be removed by the moderator via `/notifications disable`.

Messages and attachments sent to the bot via direct messages will be redirected to a forum thread configured by the operator of this application. These messages are only accessible by individuals the server administrator granted access to, and the application cannot access, edit, or delete them. Data removal requests must therefore be redirected to the guild administrator.

Moreover, moderator messages and attachments of messages prefixed with a `!` that are sent in a modmail thread will be redirected to a user via direct messages. The bot does not have the capabilities to access, edit, or delete these messages.