Welcome to the webcash-faq wiki!

Here you will find a summary of the project, design details, and FAQ.

Feel free to contribute.

tutorial for an older version of webminer (the one that produces webcash.log): https://docs.google.com/document/d/1tbVtxnoCVgvoh29o5_-jeEOoGS64gOIiVNHQOQcxXa4/edit

## Extracting webcash from webminer (default_wallet.db version)

"If you have the .db file then it is putting the secrets there. Look at the top of the .bak file and you will see a hdroot value. Put that into webcash as the master secret and recover."

"""
One of the very confusing points is that there are actually two versions of webminer with very different user experience. The default one which you build from the master branch of the webminer repo is the old version. This one generates secrets and outputs them to the file webcash.log in the current working directory. You then need to feed these secrets into @kanzure's python wallet. There are instructions in the README.

The other version, available in the sqlwallet branch, has a built-in wallet with a deterministic secret generator compatible with both the Python wallet and webcasa. The most recent binaries, pinned in this channel, are that version. The generated secrets are stored in the SQLite3-formatted file default_webcash.db, but at this time there is no code to actually spend/transfer webcash from this wallet (I've been busy, sorry!) This is why it hasn't been merged into the master branch yet. To spend these coins, you need to extract the master secret (a long hex-encoded value) from the first line of the default_webcash.bak file, the line with a hdroot entry. You can then plug these secret into webcasa to spend the webcash. BUT DO NOT REUSE THE SAME WALLET FOR MINING, OR FUNDS MIGHT GET LOST. Use webcasa to 'recover' the funds, then move the *.db and *.bak wallet files before restarting the miner, so it generates a new wallet. 
"""

from https://discord.com/channels/929473826633424986/984819709696417822/1005336442156892190

