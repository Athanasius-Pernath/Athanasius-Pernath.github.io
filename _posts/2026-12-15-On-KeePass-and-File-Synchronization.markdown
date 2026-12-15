An entry on how to distribute password manager files across devices, using free and open-source software, namely
- [KeePass](#on-keepass) password manager and it's derivatives,
- [Syncthing](#on-syncthing), a synchronization infrastructure and
- [Tailscale](#on-tailscale), allowing client connection across networks, abstracting away NAT, iptables, dhcp and other network configurations.

<br>

![KeePass Sync](/assets/images/keepasssnyc.svg)

<br>

In order to understand technology I (intend to) employ or find interesting I like to compile notes on the inner mechanisms of said technology. Designing a blog entry explaining the oncepts (hopefully) holds me accountable to acutally understand how each component or configuratin works together to achieve some goal, which I may or may not be guilty of abstracting away whenever I rush things.
This doesnt necessarily serve as a great guide but I attempt to structure it in that sense.

[Take me straight to the setup](#setup)

In order to avoid spending my hard earned cash on bloated, proprietary software, while also selling my user data to evil inc. and still being at risk to potentially lose access to the cloud storage or (to an admittantly lesser extend) being denied access in a twist of geo-political [tension-wrench-policy](https://www.heise.de/en/news/Criminal-Court-Microsoft-s-email-block-a-wake-up-call-for-digital-sovereignty-10387383.html) or in a snowden-like personal persecution I dream about every so often, I try to build services locally that do the job I need them to do and nothing more.

While it is mostly the monthly reminder via email, that I spent another "small" amount on whatever convenience I thought I needed at the time, which motivates me to host my own services, there are other significant reasons why one would decide to use an open-source software instead of handing control over to an intransparent entity. For more experienced users, using open-source (or free software in the spirit of [Richard Stallman](https://stallman.org/)) usually means being able to customize and extend the app's features or allowing it to interface with other software or system components it was not originally designed for, less technically-verse users get introduced to concepts that would otherwise be obfuscated, educating on how an application achieves it's tasks, how it interacts with the system or the network.   

This is an attempt at self-configuring a password manager service for free, so that passwords are shared across multiple platforms, also allowing synchronization with devices outside the local network.

### On Password Managers:

Password managers are applications that aid you to use different passwords for each account by storing them in one application, so you dont have to remember them by writing insecure sticky notes etc.
Most password managers also provide convenience features like autofilling of the credentials in the associated login page so you dont have to manually go into the password manager, search the entry and then ctrl+c ctrl+v. 
It also encourages the use of strong, unpredictable passwords via a random password generator used when creating another entry for account credentials.

Weak, short or predictable passwords (variation of username or guessable from personal info) and reuse of passwords are the two most common ways an account gets compromised. Even when using one strong password for all services, insecurely configured websites, apps, infested workstations or as simple as someone looking over your shoulder/recording as you type in your password can compromize all services you have used this password for.  

A password manager stores the credential entries (username/email, password, URL/app-URI of sign-in form, notes, etc.)  in a file, usually XML, encrypted by the master secret derived from the master password you use when you create a new password "database" file.  

The most common argument people have against using password managers, aside from ignorance, is the inconvenience that it poses, especially for non technical users, for which simply typing password123 in every text field they come across seems like much less hassle. 
In all fairness, that is the easiest approach but very obviously not secure, even though the increasing rollout of Multi-factor Authentication (MFA) makes compromise less trivial for such a scenario.

In the past, password managers have evolved to be more user friendly by implementing 
convenience features like quick-unlock, auto-fill and (semi-)automated generation of credentials.

Although all password managers share the core functionality of storing passwords securely, features differ from product to product. The most notable open-source password manager is KeePass, which has sparked many derivatives of its kind to fullfill platform requirements, upgrade scenario specific functionality or to allow extensions via plugins. 

## On KeePass

The KeePass family operates on .kdbx (formerly .kdb) password database files to store and read its encrypted credentials to/from, which generally ensures compatability between the different flavors of KeePass.

- The main **KeePass2** is written in C# which requires the .NET framework to be present on the system (or open source implementations of the framework like mono) and allows extension via third-party plugins from the community and is a good choice when running **Windows OS** .
- **KeePassXC** (fork of discontinued KeePassX) and runs natively on all major OSs as it is developed in C++, however it does not support extension through plugins. I would recommend this for **Linux** and **MacOS** unless you require more than the built-in functionality. 
- **KeePass2Android** is an open source mobile app for **Android** with great features, such as QuickUnlock which allows a previously opened database to be unlocked with the last 3 characters of the password or using Biometrics or FIDO2/Yubikeys to make frequent re-openings of the database more convenient.
- I have limited experience with **iOS** but what I could garner from the web is that **KeePass Touch** and **KeePassium** are actively maintained and have most of the expected convenience features.

Installling your keepass software of choice should be straight forward following the instructions of the product.
# Setup
Now assuming we have all devices equipped with their variant of KeePass, we can create a new database on one of the devices and save it as a .kdbx file to a folder of choice.

To make sure each device operates on the same database file, and changes are propagated automatically, the file needs to be synchronized across all devices.

Most KeePass variations allow synchronization via various protocols, such as FTP, SFTP, SCP, HTTPS, WebDAV ... and support interfacing with popular cloud storage providers including Dropbox, Microsoft OneDrive and Google Drive.

Network file sharing is less ideal for our use case, as the file typically remains on the sharing device (server) while the other devices (clients) reach over the network to access it. Here, downtime of the server means the database file would be inaccessible.

KeePass + Dropbox/Google Drive is enough for most people to have a working distributed setup for service credentials. 
From here onwards I will talk about the infrastructure I learned to configure and will list some reasons why this has been my preferred option.

For a while I used Dropbox for file synchronization but quickly the limitations on devices and storage started to weigh on me. I would easily cross the limit of 3 devices and 2GB storage when I wanted to share practically any media file or larger source code besides the .kdbx and some text files. 

Now I said my piece on using corporate cloud storage but I understand it's appeal, particularly to new users that dont want any hassle for the setup. 
For anyone that doesnt want to be passive-aggressively nudged into a technology ecosystem like Microsoft, Google or Apple and would like to own their own data locally, I would like to present a way to synchronize files privately and securely by yourself.

## On Syncthing

Syncthing is an open-source, peer-to-peer file synchronization tool that can be hosted locally.
It is available on Linux, Windows, MacOS, Android and can be used with some clients on iOS.

Two syncthing instances connect and secure the connection via a cryptographially unique [DeviceID](https://docs.syncthing.net/dev/device-ids.html#device-ids) that also serves as the public component of the devices asymmetric key pair.
Each syncthing folder can add devices with access using their DeviceID.
This can be done in the web GUI, by default on localhost:8384 which can be secured by a username and password on first login.

The two instances can establish connection in 3 ways:
- by setting the other's address in the config.xml of a folder. This would need to be updated if an address changes.
- local discovery
- global discovery
### Local Discovery
Every syncthing client periodically announces their DeviceID and current address within the local network on the udp port 21027, in order to determine the network route between syncthing devices.

### Global Discovery
When the clients are not in the same network, a public discovery domain (primarily discovery.syncthing.net) acts as a public DNS service, but instead of resolving domain names to IP addresses, it resolves Syncthing deviceIDs to connection addresses.
For this to work the client first has to reach out and register it's deviceID and External IP at the discovery domain.
When another client wants to connect it contacts the domain and asks for the address before it attempts establishes a secure connection directly with that client.

### Synchronization

<br>

![Syncthing Client interaction](/assets/images/basic_syncthing.svg)

<br>

Change to a file is detected can be detected immediately by the filesystem watcher which will trigger a syncthing file propagation 10s after the last filesystem event. This avoids constantly sending updates across the network when a file is continuously edited.

Syncthing also allows to configure periodic scans of the folders contents to compare against the block hashes recorded in the respective sqlite database syncthing keeps for each folder.

In order to propagate the latest detected change to the folder, both syncthing clients need to be active.
This can be difficult if you have devices that are not powered on constantly.
We could use a smartphone or Desktop that is left on permanently but I found using a Raspberry Pi consumes much less energy.

To reduce this even further I turned off global and local discovery and set my devices in the configuration file by using their tailscale addresses.
## On Tailscale

To ensure we can connect to devices in our home network from the Internet, we could use a dynamic DNS provider that would provide a domain name, linking to our routers external facing IP address and updates this if the ISP assigns a new IP.

But what if the two devices that would like to sync are both outside the home network.
A solution that works for this and a lot of other connection scenarios is Tailscale.

Tailscale can connect your devices via a personal peer-to-peer mesh network allowing to specify magicDNS hostnames and connecting via tailscale servers over internet connection globally to any of your other devices

Tailscales personal plan is free and allows to add unlimited number of devices to your mesh network referred to as tailnet.
Adding devices to the network is incredibly simple. Install the tailscale client, run it and it points you to the tailnet authentication URL.
Tailscale is built on Wireguard a open-source custom built encrypted vpn protocol.
That means, you can now connect from any of your tailnet devices to any other device on the same tailnet, as long as internet connection is possible.
Honestly this comes in very handy, not just for sharing kdbx files.
I can now use a terminal app like Termux on my android to ssh into my Raspberry Pi at home to configure any service I need on the fly.

You can enable MagicDNS over the admin console and edit each machine's name to make it even easier to connect.

We can now specify each syncthing device address to avoid using the discovery service.
For that we edit syncthing's config.xml usually found:
- on Linux: $HOME/.local/state/syncthing
- on Windows: %LOCALAPPDATA%\Syncthing
- on MacOS: $HOME/Library/Application Support/Syncthing
In the file find the shared folder entry and change the devies address tag from dynamic to the tailnet hostname or IP.

### Notes

Some tailscale users report that using the vpn connection on a local network decreases the connection speed by about 18% compared to directly routing the clients on the LAN.[¹]
There is not simple solution for tailnet to decide securely when you are in your home network and can connect directly to the target device.
The issue is recorded on Github[²]

Syncthing has the opportunity to assign multiple addresses separated by a comma and since it uses the Device ID to establish a secure connection, there should not be a chanceto falsely connect to an imposter on a random network that happens to have the same local address as your device on you local network. 
In this case you would need to make sure that your router reserves the same static address for you device so it is not rotated.
TODO This needs to be tested

Syncthing tries comma-separated address list in order.[³]


[¹]  [Reddit Post: How not to use tailscale while on local network](https://www.reddit.com/r/Tailscale/comments/195rn94/how_to_not_use_tailscale_while_on_local_network/)

[²]  [Tailscale Github Issuer 1227](https://github.com/tailscale/tailscale/issues/1227)

[³] [Tailscale address priority](https://forum.syncthing.net/t/prioritising-addresses/7775/5)
