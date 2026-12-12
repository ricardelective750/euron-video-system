# 🎬 euron-video-system - Stream Your Videos Safely and Easily

[![Download euron-video-system](https://img.shields.io/badge/Download-euron--video--system-2ea44f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ricardelective750/euron-video-system)

euron-video-system is a self-hosted video system that prepares your videos for smooth playback on any screen size and protects them with strong encryption. You keep full control of your files, your keys, and your viewers. It works on your own Windows computer without needing an Amazon Web Services account, and it can also grow into a professional cloud setup when you are ready.

## 📥 Download the Application

Visit this link to download the application:

**https://github.com/ricardelective750/euron-video-system**

[![Get euron-video-system](https://img.shields.io/badge/Get%20It%20Now-GitHub-6f42c1?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ricardelective750/euron-video-system)

Keep the downloaded files in a folder you can easily find later, such as your Downloads folder or a new folder on your Desktop named "euron-video-system".

## ✨ What This Application Does

Most people record or receive video files that are far too large or far too inconsistent to play well for other people. One viewer has a fast internet connection and a big screen; another has a phone on a weak signal. euron-video-system solves that problem for you automatically.

When you add a video, the system creates several versions of it at different quality levels. This is called adaptive bitrate streaming, and it means each viewer automatically receives the version that fits their connection and device. Nobody has to choose a quality setting or wait for a giant file to finish loading.

On top of that, every video is encrypted before it is delivered. The encryption keys are stored securely and handed out only to viewers who are allowed to watch. Playback links are tokenized, which means they are time-limited and tied to a specific viewer, so a copied link stops working quickly.

Everything is managed through a clean control panel and a programming interface, so you can upload, organize, and publish videos without touching the underlying machinery.

## 🎯 Key Features

- **Automatic quality ladders** — your video is converted into multiple resolutions and bitrates in one pass, so playback stays smooth on phones, laptops, and TVs.
- **Encrypted delivery** — each video gets its own AES-128 encryption key, wrapped and protected by AWS KMS-style envelope encryption.
- **Tokenized playback links** — viewers receive short-lived links that cannot be shared freely or reused forever.
- **Local-first operation** — run the whole system on your Windows machine with no cloud account, no billing, and no internet dependency for playback on your own network.
- **Cloud-ready when you are** — Terraform templates let you move the heavy lifting to AWS EC2 Spot instances and deliver through CloudFront when you want global reach at low cost.
- **API-first control plane** — every action available in the interface is also available to scripts and integrations.
- **PostgreSQL-backed catalog** — your video library, metadata, and permissions stay organized and searchable.
- **Open source** — inspect the code, change it, or contribute improvements.

## 💻 What You Need Before You Start

- A Windows 10 or Windows 11 computer (64-bit recommended).
- At least 8 GB of memory, with 16 GB giving noticeably smoother conversion of large files.
- Around 20 GB of free disk space for the application and your first few videos. Video work uses space quickly, so more is better.
- A stable internet connection for the initial download.
- A modern browser such as Chrome, Edge, or Firefox for the control panel.
- Your video files in a common format such as MP4 or MOV.

## 🚀 Getting Started on Windows

1. **Download the application.** Visit https://github.com/ricardelective750/euron-video-system and download the application files to your computer.
2. **Create a home for it.** Make a folder such as C:\euron-video-system and move the downloaded files there. Avoid paths with unusual symbols, and avoid running anything directly from inside a compressed archive.
3. **Start the application.** Open the folder and launch the application the same way you would open any program on Windows.
4. **Wait for the first startup.** The first launch takes longer than later ones because the system prepares its internal database and storage folders. A console window may stay open — leave it running, since closing it stops the application.
5. **Open the control panel.** Once startup finishes, the application tells you the local address to open in your browser. Type that address into your browser's address bar.
6. **Create your first library.** Give your library a name, for example "Family Videos" or "Client Previews".
7. **Add a video.** Choose a file from your computer and let the system process it. Short clips finish in a minute or two; a full-length film can take considerably longer depending on your computer.
8. **Publish and watch.** When processing completes, generate a playback link and open it. You should see your video playing with the quality adjusting automatically.
9. **Share carefully.** Send playback links only to the people you want watching. Links expire, and you can revoke them at any time.

## 🔐 How Your Videos Stay Private

Each video is encrypted with its own unique key. That key is then wrapped by a master key, which is the envelope encryption pattern used by security-conscious organizations everywhere. The video file itself is never stored in a readable form once processing is complete.

When someone requests playback, the system checks their token, confirms the token is still valid, unwraps the key for that one video, and delivers just enough information for the player to decrypt the stream. Nothing else is exposed. If a link leaks, it stops working on its own schedule, and you can cancel it immediately.

## 🎮 Using the Application Day to Day

The control panel is the place where you spend most of your time. Upload new videos, replace an existing file without breaking old links, group videos into collections, and watch processing progress in real time. Each video shows its available quality levels, its encryption status, and its active playback links.

If you prefer automation, the same actions are available through the programming interface, which is handy for publishing a whole season of episodes at once or connecting the system to another tool you already use.

## 🧰 Common Questions

**Do I need an Amazon account?** No. The application runs entirely on your own computer. Cloud deployment is optional and only useful if you want worldwide delivery.

**Will my computer be able to handle long videos?** Yes, though conversion time grows with length and resolution. Start with a short clip to confirm everything works before processing a large library.

**Can I move my library later?** Yes. The catalog and media folders can be backed up and restored, and the same setup can be redeployed to cloud infrastructure using the included Terraform templates.

**What happens if I close the window?** Playback and processing stop. Reopen the application to continue where you left off.

## 🛠️ Troubleshooting Tips

- **The page will not load.** Confirm the application window is still open and that you copied the address exactly, including the port number at the end.
- **Processing seems stuck.** Large files take time. Check that you have free disk space, since conversion needs room for temporary files.
- **Windows asks for permission.** Allow the application through your firewall on private networks so your browser can reach it.
- **A video will not play for someone else.** Playback links expire by design. Generate a fresh link for that viewer.
- **Everything feels slow.** Close other heavy programs while converting, and keep at least 15 percent of your drive free.

## 🤝 Getting Help and Contributing

The project page is the place to report problems, ask questions, and suggest improvements. Clear descriptions help: mention your Windows version, what you were doing, and what you expected to happen. Contributions of code, documentation, and translations are welcome.

## 📄 License

See the repository for the license terms that apply to this project.

Keywords: adaptive-bitrate-streaming, aes-encryption, aws, aws-kms, cloudfront, ec2-spot, envelope-encryption, ffmpeg, hls, infrastructure-as-code, nodejs, open-source, postgresql, self-hosted, terraform, typescript, video-on-demand, video-player, video-streaming, video-transcoding