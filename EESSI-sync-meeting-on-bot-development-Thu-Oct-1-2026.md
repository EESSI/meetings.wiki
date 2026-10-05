# Meeting 2026-10-01
 
Present: Sondre, Thomas, Kenneth, Bob
 
## Status
 
- GitLab support

    - Currently supported functionality: `bot:help`, `bot:show_config`, PR opened event

    - Some groundwork for `bot:build` support ([#394](https://github.com/EESSI/eessi-bot-software-layer/pull/394))
 
- Additional `bot:build` args

    - Open PRs

        - [#395](https://github.com/EESSI/eessi-bot-software-layer/pull/395)

        - [#396](https://github.com/EESSI/eessi-bot-software-layer/pull/396)
 
## WIP
 
- GitLab support for `bot:build`

    - Currently working on `tasks.build.download_pr()`

        - `GitRepository` classes + tests
 
## Plans/Wishes
 
- GitLab support

    - Put GitHub tests for build task in separate file

    - Command priority

        - Remaining: PR labeled (deploy), PR closed (cleanup), `bot:status`, `bot:cancel`
 
- Deploy

    - Change from label to command?

    - Could check a ready-to-deploy label

    - Add a command, deprecate label?
 
- Status

    - Make only one bot report!

    - Add `instance` check

        - Only in status, or in handle_bot_command()?
 
- Old PRs

    - [#310](https://github.com/EESSI/eessi-bot-software-layer/pull/310)

        - Could still be valuable, Thomas will update?

    - [#314](https://github.com/EESSI/eessi-bot-software-layer/pull/314)

        - Seems to be no merge conflicts, Thomas will update
 
- Other plans, wishes?

    - Issue 3 in [filesystem-layer#286](https://github.com/EESSI/filesystem-layer/issues/286)

        - Separate tarballs/metadata, PRs
 
- Next meeting: November 12, 9-10