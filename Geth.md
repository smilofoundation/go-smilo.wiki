`geth` is the the command line interface for running a full smilo node implemented in Go. 
It is the main deliverable of the [Frontier Release](https://github.com/smilofoundation/go-smilo/wiki/Frontier)

## Capabilities

By installing and running `geth`, you can take part in the smilo frontier live network and
* mine real ether 
* transfer funds between addresses
* create contracts and send transactions
* explore block history
* and much much more

## Install 

Supported Platforms are Linux, Mac Os and Windows.

We support two types of installation: binary or scripted install for users. 
See [Install instructions](https://github.com/smilofoundation/go-smilo/wiki/Building-Smilo) for binary and scripted installs.

Developers and community enthusiast are advised to read the [Developers' Guide](https://github.com/smilofoundation/go-smilo/wiki/Developers%27-Guide), which contains detailed instructions for manual build from source (on any platform) as well as detailed tips on testing, monitoring, contributing, debugging and submitting pull requests on github.

## Interfaces

* Javascript Console: `geth` can be launched with an interactive console, that provides a javascript runtime environment exposing a javascript API to interact with your node. [Javascript Console API](https://github.com/smilofoundation/go-smilo/wiki/JavaScript-Console) includes the `web3` javascript Ðapp API as well as an additional admin API. 
* JSON-RPC server: `geth` can be launched with a json-rpc server that exposes the [JSON-RPC API](https://github.com/smilofoundation/wiki/wiki/JSON-RPC)
* [Command line options](https://github.com/smilofoundation/go-smilo/wiki/Command-Line-Options) documents command line parameters as well as subcommands.

## Basic Use Case Documentation

* [Managing accounts](https://github.com/smilofoundation/go-smilo/wiki/Managing-your-accounts)
* [Mining](https://github.com/smilofoundation/go-smilo/wiki/mining)

**Note** buying and selling ether through exchanges is not discussed here. 

## License

The Smilo Core Protocol licensed under the [GNU Lesser General Public License](https://www.gnu.org/licenses/lgpl.html). All frontend client software (under [cmd](https://github.com/smilofoundation/go-smilo/tree/develop/cmd)) is licensed under the [GNU General Public License](https://www.gnu.org/copyleft/gpl.html).

## Reporting 

Security issues are best sent to security@smilo.org or shared in PM with devs on one of the channels (see Community and Suppport).

Non-sensitive bug reports are welcome on github. Please always state the version (on master) or commit of your build (if on develop), give as much detail as possible about the situation and the anomaly that occurred. Provide logs or stacktrace if you can.

## Contributors

Smilo is joint work of ETHDEV and the community.

Name or blame = list of contributors:
* [go-smilo](https://github.com/smilofoundation/go-smilo/graphs/contributors)
* [go-smilo](https://github.com/smilo/go-smilo/graphs/contributors)
* [cpp-smilo](https://github.com/smilo/cpp-smilo/graphs/contributors)
* [web3.js](https://github.com/smilo/web3.js/graphs/contributors)
* [ethash](https://github.com/smilo/ethash/graphs/contributors)
* [netstats](https://github.com/cubedro/eth-netstats/graphs/contributors), 
[netintelligence-api](https://github.com/cubedro/eth-net-intelligence-api/graphs/contributors)

## Community and support

### Smilo & Ethereum on social media

- Main site: https://www.smilo.org
- Forum: https://forum.smilo.org
- Github: https://github.com/Smilo-platform
- Blog: https://blog.smilo.org
- Wiki: http://wiki.smilo.org
- Twitter: http://twitter.com/smiloproject
- Reddit: http://reddit.com/r/smilo
- Meetups: http://smilo.meetup.com
- Facebook: https://www.facebook.com/smiloproject
- Youtube: http://www.youtube.com/smiloproject
- Google+: http://google.com/+EthereumOrgOfficial

### IRC 

IRC Freenode channels:
* `#smilo`: for general discussion
* `#smilo-dev`: for development specific questions and discussions
* `##smilo`: for offtopic and banter
* `#smilojs`: for questions related to web3.js and node-smilo
* `#smilo-markets`: Trading 
* `#smilo-mining` Mining
* `#dappdevs`: Dapp developers channel
* `#ethdev`: buildserver etc

[IRC Logs by ZeroGox](https://zerogox.com/bot/log)

### Gitter 

* [go-smilo Gitter](https://gitter.im/smilo/go-smilo)
* [web3.js Gitter](https://gitter.im/smilo/web3.js)
* [smilo documentation project Gitter](https://gitter.im/smilo/frontier-guide)

### Forum

- [Forum](https://forum.smilo.org/categories/go-implementation)

### The ZeroGox Bot

[ZeroGox Bot](https://zerogox.com/bot)

### Dapp developers' mailing list

https://dapplist.net/

### Helpdesk 

On gitter, irc, skype or mail to helpdesk@smilo.org
