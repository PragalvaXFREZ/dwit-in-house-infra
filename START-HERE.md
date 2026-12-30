# Your first visit to the DWIT infrastructure project

Start with a browser and 15 minutes. You can do both exercises before joining. You do not need a server account or any software installed.

## 1. Is the website working?

Open [the portal](https://infra.pragalva.me/). Pick a post and read its title. Now imagine someone tells you the homepage opens but they cannot save their writing.

Before clicking the next two links, write down whether you think both checks will give the same information.

1. Open [the process check](https://infra.pragalva.me/livez). Can the program answer a request?
2. Open [the database check](https://infra.pragalva.me/readyz). What extra fact does this answer give you?

Those short replies are data a program can read. When you see `"database":"reachable"`, the app successfully contacted its database. Saving a post also depends on your account and whether the app can write. What would you try next if both checks looked healthy but saving still failed?

## 2. Find the request your browser made

Use a laptop for this part, or pair up with someone who has one.

1. Open the homepage, right-click and choose **Inspect**. Select **Network** and reload.
2. Select the first request for the page itself. Under **Headers**, find the request URL and status code. A 200 means the server successfully answered that request.
3. Pick an image in the list. Compare its URL with the page URL. What could still work if the image request failed?

Tell a partner one thing you observed and one thing you still cannot tell. Keep cookies, screenshots of headers and sign-in details private.

## Join the next session

Give your GitHub username privately to a DWIT infrastructure mentor or the R&D Department and ask for a portal invite. Never send a password or verification code.

Once invited, select **Member sign in** on the portal with that GitHub account and open [the courses](https://infra.pragalva.me/learn). If you see an invitation message, check which GitHub account you used with your mentor.

New to Git? Start with [the Git and GitHub guide](learning/git/git-github-guide.md). When you get your first assignment, follow [the hand-in guide](learning/README.md). Bring your answer about the failed save to the first session.
