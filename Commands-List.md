Ignitiond has many commands you can run, here is a growing list of commands and their explanations:

addmultisigaddress nrequired ["key",...] ( "account" )
***
addnode <node> <add|remove|onetry>
***
addredeemscript <redeemScript> [account]
***
backupwallet "destination"
***
checkkernel [{"txid":txid,"vout":n},...] [createblocktemplate=false]
***
checkwallet
***
clearbanned
***
createmultisig nrequired ["key",...]
***
createrawtransaction [{"txid":txid,"vout":n},...] {address:amount,...}

Example Usage: createrawtransaction '[{"txid":"1191cdd4a19ca708331e9b8e5ce89e096149a32311a0fdc46290359bf8bd01e8","vout":0}]' '{"iecd348GTuV11hYKzXpj3kCWrVb8hY8VVV":1.7}'

***
darksend <Ignitionaddress> <amount>
***
decoderawtransaction <hex string>
***
decodescript <hex string>
***
dumpprivkey <Ignitionaddress>
***
dumpwallet <filename>
***
encryptwallet "passphrase"
***
getaccount "Ignitionaddress"
***
getaccountaddress "account"
***
getaddednodeinfo <dns> [node]
***
getaddressesbyaccount "account"
***
getbalance ( "account" minconf includeWatchonly )
***
getbestblockhash
***
getblock <hash> [txinfo]
***
getblockbynumber <number> [txinfo]
***
getblockcount
***
getblockhash <index>
***
getblocktemplate [params]
***
getcheckpoint
***
getconnectioncount
***
getdifficulty
***
getinfo
***
getmininginfo
***
getnettotals
***
getnewaddress ( "account" )
***
getnewpubkey [account]
***
getnewstealthaddress [label]
***
getpeerinfo
***
getrawmempool
***
getrawtransaction <txid> [verbose=0]
***
getreceivedbyaccount "account" ( minconf )
***
getreceivedbyaddress "Ignitionaddress" ( minconf )
***
getstakesubsidy <hex string>
***
getstakinginfo
***
getsubsidy [nTarget]
***
gettransaction "txid" ( includeWatchonly )
***
getwork [data]
***
getworkex [data, coinbase]
***
help [command]
***
importaddress "address" ( "label" rescan )
***
importprivkey <Harvestprivkey> [label] [rescan=true]
***
importstealthaddress <scan_secret> <spend_secret> [label]
***
importwallet <filename>
***
keypoolrefill ( newsize )
***
listaccounts ( minconf includeWatchonly)
***
listaddressgroupings
***
listbanned
***
listreceivedbyaccount ( minconf includeempty includeWatchonly)
***
listreceivedbyaddress ( minconf includeempty includeWatchonly)
***
listsinceblock ( "blockhash" target-confirmations includeWatchonly)
***
liststealthaddresses [show_secrets=0]
***
listtransactions ("account" count from includeWatchonly)
***
listunspent [minconf=1] [maxconf=9999999]  ["address",...]
***
makekeypair [prefix]
***
masternode "command"... ( "passphrase" )
***
masternodelist ( "mode" "filter" )
***
move "fromaccount" "toaccount" amount ( minconf "comment" )
***
ping
***
repairwallet
***
resendtx
***
reservebalance [<reserve> [amount]]
***
scanforalltxns [fromHeight]
***
scanforstealthtxns [fromHeight]
***
searchrawtransactions <address> [verbose=1] [skip=0] [count=100]
***
sendalert <message> <privatekey> <minver> <maxver> <priority> <id> [cancelupto]
***
sendfrom "fromaccount" "toIgnitionaddress" amount ( minconf "comment" "comment-to" )
***
sendmany "fromaccount" {"address":amount,...} ( minconf "comment" )
***
sendrawtransaction <hex string>
***
sendtoaddress "Ignitionaddress" amount ( "comment" "comment-to" )
***
sendtostealthaddress <stealth_address> <amount> [comment] [comment-to] [narration]
***
setaccount "Ignitionaddress" "account"
***
setban "ip(/netmask)" "add|remove" (bantime) (absolute)
***
settxfee amount
***
signmessage "Ignitionaddress" "message"
***
signrawtransaction <hex string> [{"txid":txid,"vout":n,"scriptPubKey":hex,"redeemScript":hex},...] [<privatekey1>,...][sighashtype="ALL"]
***
smsgaddkey <address> <pubkey>
***
smsgbuckets [stats|dump]
***
smsgdisable
***
smsgenable
***
smsggetpubkey <address>
***
smsginbox [all|unread|clear]
***
smsglocalkeys `[whitelist|all|wallet|recv <+/-> <address>|anon <+/-> <address>]`
***
smsgoptions [list|set <optname> <value>]
***
smsgoutbox [all|clear]
***
smsgscanbuckets
***
smsgscanchain
***
smsgsend <addrFrom> <addrTo> <message>
***
smsgsendanon <addrTo> <message>
***
spork <name> [<value>]
***
stop
***
submitblock <hex data> [optional-params-obj]
***
validateaddress <Ignitionaddress>
***
validatepubkey <Harvestpubkey>
***
verifymessage <Ignitionaddress> <signature> <message>
