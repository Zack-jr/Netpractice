*This project has been created as part of the 42 curriculum by <zalabib->.*

# NetPractice

## Description

NetPractice is a practical introduction to computer networking. It consists of 10 levels, each showing a small simulated network that doesn't work. The goal of each level is to make the network work by changing the editable fields (IP addresses, subnet masks, default gateways and routing tables) until every goal at the top of the page is reached.

The networks are simulated and run entirely in a training interface in the web browser. No real network is configured.

Each level builds on the previous ones:

- Putting two hosts in the same subnet with matching IP addresses and masks
- Connecting devices through a switch, which joins hosts on the same subnet
- Connecting different subnets through a router, with a default gateway on each host
- Writing routing tables so packets can cross several routers
- Reaching the Internet, which requires public addresses and a route back to your network

## Instructions

### Running the training interface

1. Download the project archive from the project page and extract it into any folder.
2. In that folder, run:

   ```bash
   ./run.sh
   ```

   This starts a local web server and opens the training interface in your default browser.

3. If `run.sh` doesn't work, start the server manually and open the page yourself:

   ```sh
   python3 -m http.server 49242
   ```

   Then go to `http://localhost:49242`. You can use another port if you want.

### Solving a level

1. Enter your 42 login in the field on the home page so the levels use your personal configuration.
2. Read the goals at the top of the level.
3. Change the editable (white) fields. The grey fields are fixed.
4. Click **Check again** to test your configuration. If it fails, read the logs at the bottom of the page.
5. When the level is solved, move on with the button that appears.

The **Evaluation** tab generates three random levels from 6 to 10 with a 15-minute timer, the same format as the defense. You can use it for timed practice.

### Exporting configurations

Before leaving each level, click **Get my config** to download that level's configuration file.

### Submission

- The repository must contain **10 exported configuration files**, one per level, placed **at the root of the repository**.
- The login entered in the interface must be your own, because the exported configurations depend on it.
- This `README.md` must be at the root of the repository.
- During the defense, three random levels must be solved within a time limit, with no external tools except a simple calculator such as `bc`.

## Resources

### Networking concepts studied

- **TCP/IP addressing:** the structure of an IPv4 address (32 bits, 4 bytes), and its network and host parts
- **Subnet masks and CIDR notation:** for example, /24 = 255.255.255.0; block sizes; network, broadcast and usable addresses
- **Default gateways:** the router interface a host sends traffic to when the destination is outside its own subnet
- **Routers:** devices that connect different subnets and forward packets according to a routing table (destination → next hop)
- **Switches:** devices that connect hosts on the same subnet, with no IP address and no routing
- **Public and private addresses:** private ranges (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16) aren't routed over the Internet
- **OSI layers:** switches work at layer 2 (data link), while routers and IP work at layer 3 (network)

### References

For this project, I used one youtube video, as well as AI (Claude, Siri) in order to understand new concepts.

https://www.youtube.com/watch?v=HQUw0CfQWAM&t=1097s

### Use of AI

I used AI to take notes, clarify some questions or obscure points and help me find bugs inside my logic and
alert me on specific knowledge I must have to avoid certain traps.
