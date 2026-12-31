# Triage roles

Use these mappings when a skill asks to apply a triage role. Record the reason and next step with
`pm log`. Use the board's native states and dependency fields.

| Role              | Board state or action                                                                                            |
| ----------------- | ---------------------------------------------------------------------------------------------------------------- |
| `needs-triage`    | Keep the task in `todo` and record that maintainer triage is pending.                                            |
| `needs-info`      | Set `status=waiting` and describe the question in `waiting_on`. Return to `todo` when the answer arrives.        |
| `ready-for-agent` | Keep the task in `todo` with an actionable spec and no unresolved dependencies. Check that `pm ready` offers it. |
| `ready-for-human` | Set `status=waiting` and name the required human action in `waiting_on`.                                         |
| `wontfix`         | Set `status=dropped` and record the decision.                                                                    |

Tasks can appear in `pm ready` before a maintainer triages them. Read the task and its latest
log entry before claiming it. Use dependency edges for other tracked tasks that block the work.
