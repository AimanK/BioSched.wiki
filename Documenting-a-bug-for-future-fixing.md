The issue:
When i register a new user, via Curl or Postman, I immediately get an error response via curl, but upon further investigation, the user was persisted into the database and I get a response in the console output of duplicate entity email (blah@email.com), then I run login via curl for that newly created user, and get success 200 with my token, pretty strange.


💣 What’s Likely Happening
The user is being saved to the DB, probably before the error is triggered.

The error is likely happening after persistence—maybe during token generation or response writing.

You're getting a 403 Forbidden, which implies some kind of security filter (or @PreAuthorize) is kicking in and rejecting the request.