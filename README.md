# NZLXM

A portfolio hub for independently versioned software engineering projects.

| Project | Status |
| --- | --- |
| [Astue](https://github.com/Zsteok/Astue) | Local-first desktop-to-Android workbench for task handoff, reviews, and approvals — Windows workbench + native Android client over a shared bridge, offline mock and local-model modes with no cloud account required |
| [Clinic Roster](https://github.com/Zsteok/clinic-roster) | Runnable offline hospital operations demo |
| [Phone](https://github.com/Zsteok/Phone) | SIM keep-number reminder — web app and zero-permission Android app with local-only data |
| [Maintenance Work Orders](https://github.com/Zsteok/maintenance-work-orders) | Project brief |
| [Club Equipment Loans](https://github.com/Zsteok/club-equipment-loans) | Project brief |

## Get the projects

```sh
git clone --recurse-submodules https://github.com/Zsteok/NZLXM.git
```

Clinic Roster, Maintenance Work Orders, and Club Equipment Loans are Git submodules of this hub, each with its own repository and commit history. Astue and Phone are standalone repositories linked above. Clinic Roster is checked out at `1/` so the Windows demo can use `D:\NZLXM\1` for its code and local data. See the Clinic Roster README for startup instructions.
