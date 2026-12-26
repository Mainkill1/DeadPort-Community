<div align="center">

# DeadPort

**See what your apps connect to. Decide what gets through.**

An application firewall for Windows and Linux, with live traffic, DNS filtering and clear answers about why something was blocked.

[Download 0.1.51 for Windows or Linux](https://github.com/Mainkill1/DeadPort-Community/releases/tag/v0.1.51)  
[Features](#features) · [Plans](#plans) · [Get started](#get-started)

<img src="https://github.com/user-attachments/assets/dca6e917-b379-45e7-b4bc-dc1a660961d3" alt="DeadPort Overview showing live upload and download speeds, the busiest apps and connections that would have been blocked" width="900">

</div>

> [!NOTE]
> Builds are unsigned and paid for features are currently not available.  
> This is not a perfected release, we are in beta. This software can have issues.  
> Please report any bugs under [Issues](https://github.com/Mainkill1/DeadPort-Community/issues)

## Why DeadPort?

Most apps go online without telling you. DeadPort shows you which app is connecting, where it's going and how much it's sending. You can then allow it, block it or have DeadPort ask you.

- **Try it before you enforce it.** DeadPort starts in Observe, which shows what your rules would do without blocking anything.
- **Find out why.** Logs show the decision for each recorded connection and the rule behind it, when known.
- **Keep your history to yourself.** Activity stays on your PC unless you export it or turn on a feature that sends it, such as email alerts.

## Features

### Ask before an app connects

When an app set to Prompt tries to connect, you see its name, signature and destination. Allow or block it once, for a while or for good. You can also block a whole folder at once. Pro and Elite can allow one too, which is handy for software you build yourself.

<img src="https://github.com/user-attachments/assets/8b5d8e16-1fc8-43f4-861f-b6ba85510594" alt="A DeadPort prompt asking whether to allow or block a folder" width="800">

### Control every app from one list

Set local network and Internet access for each app. Search, filter and group the list, or change several apps at once.

<img src="https://github.com/user-attachments/assets/513b3da3-8922-47a5-8135-83b39720f2ce" alt="The Apps page with local network and Internet permissions for each app" width="800">


### Watch traffic live

See open connections by app or destination, then use Timeline to look into a spike. The map estimates where your connections go.

| Live connections | World map |
| --- | --- |
| <img src="https://github.com/user-attachments/assets/59778292-097b-45f2-9814-b72457fb48eb" alt="Live connections grouped by app with speeds and decisions"> | <img src="https://github.com/user-attachments/assets/06dfb401-180d-4caf-9fc2-b0bea010717c" alt="A world map of estimated connection locations"> |
| **Timeline** | **Logs** |
| <img src="https://github.com/user-attachments/assets/b8954e38-50fc-4519-88e2-2a6cad878d09" alt="A traffic timeline with a breakdown by app"> | <img src="https://github.com/user-attachments/assets/d0ca8273-8d68-4164-9855-60a94225c03e" alt="Firewall logs with details of the rule behind a decision"> |

### Filter DNS

Block ads, trackers and other unwanted domains using lists you choose. If a site stops working, **Something broke?** shows recent blocks so you can allow the right one.

<img src="https://github.com/user-attachments/assets/4db4b77c-a507-4a24-aef3-cc9970408b34" alt="DNS filtering with a query chart, the most blocked domains and a query log" width="800">

### Spot suspicious behavior with Shield

Shield can report apps that open browser or Discord sign-in files, or contact addresses on mining and malware lists. Paid plans add more checks and automatic responses. Shield is off until you turn it on, and it works alongside your antivirus instead of replacing it.

<img src="https://github.com/user-attachments/assets/b0eb2768-0b3e-4487-a00a-5e0affbcf92c" alt="Shield Overview with six areas of monitoring and recent activity" width="800">

### See which devices are noisy

Neighbors listens for devices announcing themselves on your local network and shows which are loudest. It never scans your network. *Pro and Elite.*

<img src="https://github.com/user-attachments/assets/364b97ff-3480-4b8d-84a3-db1fd05fc371" alt="The Neighbors page ranking local devices by broadcast traffic" width="800">

### Cut the connection in an emergency

The kill switch turns off your network adapters. **Restore network** brings them back. Both are included in every plan.

<details>
<summary><b>Prefer a light theme?</b></summary>
<br>
<img src="https://github.com/user-attachments/assets/c57e7004-5654-4047-ae2d-68b05912223a" alt="DeadPort Overview in the light theme" width="800">
</details>

## Plans

| | Free | Pro | Elite |
| --- | :---: | :---: | :---: |
| App and network rules, prompts | ✓ | ✓ | ✓ |
| Kill switch and recovery | ✓ | ✓ | ✓ |
| DNS filtering | 3 lists | More lists, scheduled updates | More lists, scheduled updates |
| Shield | Reports only | More checks and automatic responses | More checks and automatic responses |
| Connection log | Up to 6 hours | Up to 90 days | No time limit |
| Map and per-app timeline | Last 5 minutes | Up to 90 days | No time limit |
| Let new apps connect, then ask | | ✓ | ✓ |
| Neighbors, profiles and schedules | | ✓ | ✓ |
| Email alerts and system log forwarding | | | ✓ |
| Remote repair access | | | ✓ |
| Portable mode | | | ✓ |

Longer history is optional and has a disk limit you choose. Pro and Elite aren't on sale yet.

## Get started

| Platform | Status |
| --- | --- |
| Windows x64 | Current test build |
| Linux | Preview with a desktop app and firewall |
| macOS | Pending Testing |

1. [Download the 0.1.51 prerelease](https://github.com/Mainkill1/DeadPort-Community/releases/tag/v0.1.51) and follow the installation steps for your platform.
2. Leave DeadPort in **Observe** while you use your apps as usual.
3. Open **Overview** and review the apps it found.
4. Switch to **Protect** when you're happy with the results.

If you use another firewall, check for conflicts before turning on Protect. A block in either one can stop an app from connecting.

## Help and feedback

Found a bug or have an idea? Open an issue with your DeadPort version, your operating system and what happened. Remove app paths, addresses and other private details from screenshots and logs first.

## License

No license has been chosen yet. Until one is added, all rights are reserved.
