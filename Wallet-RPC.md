# Safex Wallet RPC Documentation
This is list of safex-wallet-rpc calls. Each item has input and output explained, with examples of each. The app safex-wallet-rpc is standalone program. 

All safex-wallet-rpc methods use the same JSON RPC interface. 
<pre><code>IP=127.0.0.1
PORT=17402
METHOD="make_integrated_address"
PARAMS="{\"payment_id\":\"1234567890123456789012345678900012345678901234567890123456789000\"}"
curl \
    -X POST http://$IP:$PORT/json_rpc \
    -d '{"jsonrpc":"2.0","id":"0","method":"'$METHOD'","params":'"$PARAMS"'}' \
    -H 'Content-Type: application/json'
</code></pre>

If the safex-wallet-rp was executed with <code>--rpc-login</code> argument as <code>username:password</code>, then follow this example:

<pre>
<code class="json">
IP=127.0.0.1
PORT=17402
METHOD="make_integrated_address"
PARAMS="{\"payment_id\":\"1234567890123456789012345678900012345678901234567890123456789000\"}"
curl \
    -u username:password --digest \
    -X POST http://$IP:$PORT/json_rpc \
    -d '{"jsonrpc":"2.0","id":"0","method":"'$METHOD'","params":'"$PARAMS"'}' \
    -H 'Content-Type: application/json'
</code></pre>

Note: Safex blockchain has two currency allowed within. Safex Cash (Safex) and Safex Token (SFT). Safex Cash is divisible up to 10 decimal places. Every value is rendered in atomic units. Atomic unit refer to smallest fraction of 1 Safex coin.

NOTE2: Safex Tokens are not divisible but value is still expressed in atomic  units.

This document is updated on 21st December 2018.

Index of JSON RPC Methods:
* <a href="#refresh"> refresh </a>
* <a href="#get_balance"> get_balance </a>
* <a href="#get_address"> get_address </a>
* <a href="#create_address"> create_address </a>
* <a href="#label_address"> label_address </a>
* <a href="#get_accounts"> get_accounts </a>
* <a href="#create_account"> create_account </a>
* <a href="#label_account"> label_account </a>
* <a href="#get_account_tags"> get_account_tags </a>
* <a href="#tag_accounts"> tag_accounts </a>
* <a href="#untag_accounts"> untag_accounts </a>
* <a href="#set_account_tag_description"> set_account_tag_description </a>
* <a href="#get_height"> get_height </a>
* <a href="#transfer"> transfer </a>
* <a href="#transfer_token"> transfer_token </a>
* <a href="#transfer_split"> transfer_split </a>
* <a href="#transfer_token_split"> transfer_token_split </a>
* <a href="#sweep_dust"> sweep_dust </a>
* <a href="#sweep_all"> sweep_all </a>
* <a href="#sweep_single"> sweep_single </a>
* <a href="#relay_tx"> relay_tx </a>
* <a href="#store"> store </a>
* <a href="#get_payments"> get_payments </a>
* <a href="#get_bulk_payments"> get_bulk_payments </a>
* <a href="#incoming_transfers"> incoming_transfers </a>
* <a href="#query_key"> query_key </a>
* <a href="#make_integrated_address"> make_integrated_address </a>
* <a href="#split_integrated_address"> split_integrated_address </a>
* <a href="#stop_wallet"> stop_wallet </a>
* <a href="#rescan_blockchain"> rescan_blockchain </a>
* <a href="#set_tx_notes"> set_tx_notes </a>
* <a href="#get_tx_notes"> get_tx_notes </a>
* <a href="#set_attribute"> set_attribute </a>
* <a href="#get_attribute"> get_attribute </a>
* <a href="#get_tx_key"> get_tx_key </a>
* <a href="#check_tx_key"> check_tx_key </a>
* <a href="#get_tx_proof"> get_tx_proof </a>
* <a href="#check_tx_proof"> check_tx_proof </a>
* <a href="#get_spend_proof"> get_spend_proof </a>
* <a href="#check_spend_proof"> check_spend_proof </a>
* <a href="#get_reserve_proof"> get_reserve_proof </a>
* <a href="#check_reserve_proof"> check_reserve_proof </a>
* <a href="#get_transfers"> get_transfers </a>
* <a href="#get_transfer_by_txid"> get_transfer_by_txid </a>
* <a href="#sign"> sign </a>
* <a href="#verify"> verify </a>
* <a href="#export_key_images"> export_key_images </a>
* <a href="#import_key_images"> import_key_images </a>
* <a href="#make_uri"> make_uri </a>
* <a href="#parse_uri"> parse_uri </a>
* <a href="#get_address_book"> get_address_book </a>
* <a href="#add_address_book"> add_address_book </a>
* <a href="#delete_address_book"> delete_address_book </a>
* <a href="#rescan_spent"> rescan_spent </a>
* <a href="#start_mining"> start_mining </a>
* <a href="#stop_mining"> stop_mining </a>
* <a href="#get_languages"> get_languages </a>
* <a href="#create_wallet"> create_wallet </a>
* <a href="#open_wallet"> open_wallet </a>
* <a href="#is_multisig"> is_multisig </a>
* <a href="#get_available_interest"> get_available_interest </a>




<h2 id="refresh"><strong>refresh</strong></h3>

<p>Refresh a wallet after openning.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>start_height</em> - unsigned int; (Optional) The block height from which to start refreshing.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>blocks_fetched</em> - unsigned int; Number of new blocks scanned.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://localhost:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"refresh","params":{"start_height":50}}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "blocks_fetched": 1700,
  }
}
</code></pre></div></div>

<h2 id="get_balance">get_balance </h2>
<p>Return the wallet's balance.</p>

<p>Alias: <em>getbalance</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>account_index</em> - unsigned int; Return balance for this account.</li>
  <li><em>address_indices</em> - array of unsigned int; (Optional) Return balance detail for those subaddresses.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>balance</em> - unsigned int; The total balance of the current safex-wallet-rpc in session.</li>
  <li><em>unlocked_balance</em> - unsigned int; Unlocked funds are those funds that are sufficiently deep enough in the Safex blockchain to be considered safe to spend.</li>
  <li><em>multisig_import_needed</em> - boolean; True if importing multisig data is needed for returning a correct balance.</li>
  <li><em>per_subaddress</em> - array of subaddress information; Balance information for each subaddress in an account.
    <ul>
      <li><em>address_index</em> - unsigned int; Index of the subaddress in the account.</li>
      <li><em>address</em> - string; Address at this index. Base58 representation of the public keys.</li>
      <li><em>balance</em> - unsigned int; Balance for the subaddress (locked or unlocked).</li>
      <li><em>unlocked_balance</em> - unsigned int; Unlocked balance for the subaddress.</li>
      <li><em>label</em> - string; Label for the subaddress.</li>
      <li><em>num_unspent_outputs</em> - unsigned int; Number of unspent outputs available for the subaddress.</li>
    </ul>
  </li>
</ul>

<p>Example:</p>

<div><pre><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_balance","params":{"account_index":0,"address_indices":[0,1]}}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "balance": 2149284707144814,
        "multisig_import_needed": false,
        "per_subaddress": [
            {
                "address": "Safex5ztEZcNUScmGWJYEsPHaBPXbenyXaigRJrvrnEX6CUQjuEkgcgBomBp3cseeNLurzSzdzcThDdC7xFjPFuU2PjNFLfJH6J1E",
                "address_index": 0,
                "balance": 2149284707144814,
                "label": "Primary account",
                "num_unspent_outputs": 4383,
                "num_unspent_token_outputs": 1272,
                "token_balance": 304780000000000,
                "unlocked_balance": 2149284707144814,
                "unlocked_token_balance": 304780000000000
            }
        ],
        "token_balance": 304780000000000,
        "unlocked_balance": 2149284707144814,
        "unlocked_token_balance": 304780000000000
    }
}
</code></pre>
</div>

<h2 id="get_address">get_address </h2>
<p>Return the wallet's addresses for an account. Optionally filter for specific set of subaddresses.</p>
<p> NOTE: Subaddresses are currently not supported in Safex blockchain (v2). </p>
<p>Alias: <em>getaddress</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>account_index</em> - unsigned int; Return subaddresses for this account.</li>
  <li><em>address_index</em> - array of unsigned int; (Optional) List of subaddresses to return from an account.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>address</em> - string; The 95-character hex address string of the safex-wallet-rpc in session.</li>
  <li><em>addresses</em> array of addresses informations
    <ul>
      <li><em>address</em> string; The 95-character hex (sub)address string.</li>
      <li><em>label</em> string; Label of the (sub)address</li>
      <li><em>address_index</em> unsigned int; index of the subaddress</li>
      <li><em>used</em> boolean; states if the (sub)address has already received funds</li>
    </ul>
  </li>
</ul>

<p>Example:</p>

<div><pre><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_address","params":{"account_index":0,"address_index":[0,1,4]}}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "address": "Safex5ztEZcNUScmGWJYEsPHaBPXbenyXaigRJrvrnEX6CUQjuEkgcgBomBp3cseeNLurzSzdzcThDdC7xFjPFuU2PjNFLfJH6J1E",
        "addresses": [
            {
                "address": "Safex5ztEZcNUScmGWJYEsPHaBPXbenyXaigRJrvrnEX6CUQjuEkgcgBomBp3cseeNLurzSzdzcThDdC7xFjPFuU2PjNFLfJH6J1E",
                "address_index": 0,
                "label": "Primary account",
                "used": true
            },
            {
                "address": "SafextsyrrJLcHfQf2AGg2BwAVYKFJwJvm2KE3CT9RzY45M1aiaLs52rbMLJMs8hhcJMh8V7auFHVXR6GjcKxf8gSzcHE6oauQq6S31",
                "address_index": 1,
                "label": "",
                "used": false
            },
            {
                "address": "SafextsyrhUhEUR4dM3o7Pn97nEFiiGNfbcXiekBzMD8Qp7hFcJX2VRjkGPdFmoX9VS8KJ71dasMTiRjbQhYabqKS8dpaYXkmT6BM4T",
                "address_index": 4,
                "label": "",
                "used": false
            }
        ]
    }
}
</code></pre>
</div>

<h2 id="create_address">create_address </h2>

<p>Create a new address for an account. Optionally, label the new address.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>account_index</em> - unsigned int; Create a new address for this account.</li>
  <li><em>label</em> - string; (Optional) Label for the new address.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>address</em> - string; Newly created address. Base58 representation of the public keys.</li>
  <li><em>address_index</em> - unsigned int; Index of the new address under the input account.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"create_address","params":{"account_index":0,"label":"new-sub"}}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "address": "SafextsyrprLt5sRkU4Y1gXgAfo9ijSkmZ3M6nmKc8dFRqFg1GbRsNQW3MGPiBSYRrhDE5UqDGzGVkKe2GNJVeuf9E4Rurfj5UzPM54",
        "address_index": 3
    }
}
</code></pre>
</div>

<h2 id="label_address">label_address </h2>
<p>Label an address.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>index</em> - subaddress index; JSON Object containing the major &amp; minor address index:
    <ul>
      <li><em>major</em> - unsigned int; Account index for the subaddress.</li>
      <li><em>minor</em> - unsigned int; Index of the subaddress in the account.</li>
    </ul>
  </li>
  <li><em>label</em> - string; Label for the address.</li>
</ul>

<p>Outputs: <em>None</em>.</p>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"label_address","params":{"index":{"major":0,"minor":3},"label":"myLabel"}}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
  }
}
</code></pre>
</div>

<h2 id="get_accounts">get_accounts </h2>
<p>Get all accounts for a wallet. Optionally filter accounts by tag.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>tag</em> - string; (Optional) Tag for filtering accounts.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>subaddress_accounts</em> - array of subaddress account information:
    <ul>
      <li><em>account_index</em> - unsigned int; Index of the account.</li>
      <li><em>balance</em> - unsigned int; Balance of the account (locked or unlocked).</li>
      <li><em>base_address</em> - string; Base64 representation of the first subaddress in the account.</li>
      <li><em>label</em> - string; (Optional) Label of the account.</li>
      <li><em>tag</em> - string; (Optional) Tag for filtering accounts.</li>
      <li><em>unlocked_balance</em> - unsigned int; Unlocked balance for the account.</li>
    </ul>
  </li>
  <li><em>total_balance</em> - unsigned int; Total balance of the selected accounts (locked or unlocked).</li>
  <li><em>total_unlocked_balance</em> - unsigned int; Total unlocked balance of the selected accounts.</li>
</ul>

<p>Example:</p>

<div><pre><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_accounts","params":{"tag":"myTag"}}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "subaddress_accounts": [{
      "account_index": 0,
      "balance": 157663195572433688,
      "base_address": "55LTR8KniP4LQGJSPtbYDacR7dz8RBFnsfAKMaMuwUNYX6aQbBcovzDPyrQF9KXF9tVU6Xk3K8no1BywnJX6GvZX8yJsXvt",
      "label": "Primary account",
      "tag": "myTag",
      "unlocked_balance": 157443303037455077
    },{
      "account_index": 1,
      "balance": 0,
      "base_address": "77Vx9cs1VPicFndSVgYUvTdLCJEZw9h81hXLMYsjBCXSJfUehLa9TDW3Ffh45SQa7xb6dUs18mpNxfUhQGqfwXPSMrvKhVp",
      "label": "Secondary account",
      "tag": "myTag",
      "unlocked_balance": 0
    }],
    "total_balance": 157663195572433688,
    "total_unlocked_balance": 157443303037455077
  }
}
</code></pre>
</div>

<h2 id="create_account"> create_account </h2>

<p>Create a new account with an optional label.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>label</em> - string; (Optional) Label for the account.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>account_index</em> - unsigned int; Index of the new account.</li>
  <li><em>address</em> - string; Address for this account. Base58 representation of the public keys.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"create_account","params":{"label":"Secondary account"}}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "account_index": 1,
        "address": "Safextsyqq9qC6TDVq1CXKEvccGmbLYJZq7JWZJM6VbePgSAsGPFGnkwSjmfp5WUN5KmBfFQtuSCbJF9CSp2S96Y7hdu6xujzePg71G"
    }
}
</code></pre>
</div>

<h2 id="label_account"> label_account </h2>

<p>Label an account.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>account_index</em> - unsigned int; Apply label to account at this index.</li>
  <li><em>label</em> - string; Label for the account.</li>
</ul>

<p>Outputs: <em>None</em>.</p>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"label_account","params":{"account_index":0,"label":"Primary account"}}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {}
}
</code></pre>
</div>

<h2 id="get_account_tags"> get_account_tags </h2>
<p>Get a list of user-defined account tags.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs:</p>

<ul>
  <li><em>account_tags</em> - array of account tag information:
    <ul>
      <li><em>tag</em> - string; Filter tag.</li>
      <li><em>label</em> - string; Label for the tag.</li>
      <li><em>accounts</em> - array of int; List of tagged account indices.</li>
    </ul>
  </li>
</ul>

<p>Example:</p>

<div><pre><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_account_tags","params":""}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "account_tags": [{
      "accounts": [0],
      "label": "Test tag",
      "tag": "myTag"
    }]
  }
}
</code></pre>
</div>

<h2 id="tag_accounts"> tag_accounts </h2>

<p>Apply a filtering tag to a list of accounts.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>tag</em> - string; Tag for the accounts.</li>
  <li><em>accounts</em> - array of unsigned int; Tag this list of accounts.</li>
</ul>

<p>Outputs: <em>None</em>.</p>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"tag_accounts","params":{"tag":"myTag","accounts":[0,1]}}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
  }
}
</code></pre>
</div>

<h2 id="untag_accounts"> untag_accounts </h2>
<p>Remove filtering tag from a list of accounts.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>accounts</em> - array of unsigned int; Remove tag from this list of accounts.</li>
</ul>

<p>Outputs: <em>None</em>.</p>

<p>Example:</p>

<div><pre><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"untag_accounts","params":{"accounts":[1]}}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
  }
}
</code></pre>
</div>

<h2 id="set_account_tag_description"> set_account_tag_description </h2>

<p>Set description for an account tag.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>tag</em> - string; Set a description for this tag.</li>
  <li><em>description</em> - string; Description for the tag.</li>
</ul>

<p>Outputs: <em>None</em>.</p>

<p>Example:</p>

<div><pre><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"set_account_tag_description","params":{"tag":"myTag","description":"Test tag"}}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
  }
}
</code></pre>
</div>

<h2 id="get_height"> get_height </h2>
<p>Returns the wallet's current block height.</p>

<p>Alias: <em>getheight</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs:</p>

<ul>
  <li><em>height</em> - unsigned int; The current safex-wallet-rpc's blockchain height. If the wallet has been offline for a long time, it may need to catch up with the daemon.</li>
</ul>

<p>Example:</p>

<div><pre><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_height"}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "height": 68776
    }
}
</code></pre>
</div>

<h2 id="transfer"> transfer </h2>

<p>Send Safex Cash to a number of recipients.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>destinations</em> - array of destinations to receive Safex:
    <ul>
      <li><em>amount</em> - unsigned int; Amount to send to each destination, in atomic units.</li>
      <li><em>address</em> - string; Destination public address.</li>
    </ul>
  </li>
  <li><em>account_index</em> - unsigned int; (Optional) Transfer from this account index. (Defaults to 0)</li>
  <li><em>subaddr_indices</em> - array of unsigned int; (Optional) Transfer from this set of subaddresses. (Defaults to 0)</li>
  <li><em>priority</em> - unsigned int; Set a priority for the transaction. Accepted Values are: 0-3 for: default, unimportant, normal, elevated, priority.</li>
  <li><em>mixin</em> - unsigned int; Number of outputs from the blockchain to mix with (0 means no mixing).</li>
  <li><em>ring_size</em> - unsigned int; Number of outputs to mix in the transaction (this output + N decoys from the blockchain).</li>
  <li><em>unlock_time</em> - unsigned int; Number of blocks before the safex coins can be spent (0 to not add a lock).</li>
  <li><em>payment_id</em> - string; (Optional) Random 32-byte/64-character hex string to identify a transaction.</li>
  <li><em>get_tx_key</em> - boolean; (Optional) Return the transaction key after sending.</li>
  <li><em>do_not_relay</em> - boolean; (Optional) If true, the newly created transaction will not be relayed to the safex network. (Defaults to false)</li>
  <li><em>get_tx_hex</em> - boolean; Return the transaction as hex string after sending (Defaults to false)</li>
  <li><em>get_tx_metadata</em> - boolean; Return the metadata needed to relay the transaction. (Defaults to false)</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>amount</em> - Amount transferred for the transaction.</li>
  <li><em>fee</em> - Integer value of the fee charged for the txn.</li>
  <li><em>multisig_txset</em> - Set of multisig transactions in the process of being signed (empty for non-multisig).</li>
  <li><em>tx_blob</em> - Raw transaction represented as hex string, if get_tx_hex is true.</li>
  <li><em>tx_hash</em> - String for the publically searchable transaction hash.</li>
  <li><em>tx_key</em> - String for the transaction key if get_tx_key is true, otherwise, blank string.</li>
  <li><em>tx_metadata</em> - Set of transaction metadata needed to relay this transfer later, if get_tx_metadata is true.</li>
  <li><em>unsigned_txset</em> - String. Set of unsigned tx for cold-signing purposes.</li>
</ul>

<p>Example:</p>

<div ><pre><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"transfer","params":{
"destinations":[{"amount":100000000000,"address":"SafextzWm72eF3ViP6tk3L14KqmRc59rPg2MzSfSh8Y8JnHfKXQ2pgbM38iqZZfLkY13FdpQJxdw5WXXJDw1iPh8b3cDNjU7ha5yu"}],"account_index":0,"priority":0,"ring_size":7,"get_tx_key": true}}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "amount": 100000000000,
        "fee": 300400050,
        "multisig_txset": "",
        "tx_blob": "",
        "tx_hash": "2aff75d5165d869db109288f11fc617736d60b008d3d3f91e12af37c338c043f",
        "tx_key": "145123f2575db42cb32165664d6e9ca73e099a71ccf8f4f317e193ab620cd605",
        "tx_metadata": ""
    }
}
</code></pre>
</div>

<h2 id="transfer_token"> transfer_token </h2>

<p>Send Safex Token to a number of recipients.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>destinations</em> - array of destinations to receive SFT:
    <ul>
      <li><em>amount</em> - unsigned int; Amount to send to each destination, in atomic units.</li>
      <li><em>address</em> - string; Destination public address.</li>
    </ul>
  </li>
  <li><em>account_index</em> - unsigned int; (Optional) Transfer from this account index. (Defaults to 0)</li>
  <li><em>subaddr_indices</em> - array of unsigned int; (Optional) Transfer from this set of subaddresses. (Defaults to 0)</li>
  <li><em>priority</em> - unsigned int; Set a priority for the transaction. Accepted Values are: 0-3 for: default, unimportant, normal, elevated, priority.</li>
  <li><em>mixin</em> - unsigned int; Number of outputs from the blockchain to mix with (0 means no mixing).</li>
  <li><em>ring_size</em> - unsigned int; Number of outputs to mix in the transaction (this output + N decoys from the blockchain).</li>
  <li><em>unlock_time</em> - unsigned int; Number of blocks before the safex coins can be spent (0 to not add a lock).</li>
  <li><em>payment_id</em> - string; (Optional) Random 32-byte/64-character hex string to identify a transaction.</li>
  <li><em>get_tx_key</em> - boolean; (Optional) Return the transaction key after sending.</li>
  <li><em>do_not_relay</em> - boolean; (Optional) If true, the newly created transaction will not be relayed to the safex network. (Defaults to false)</li>
  <li><em>get_tx_hex</em> - boolean; Return the transaction as hex string after sending (Defaults to false)</li>
  <li><em>get_tx_metadata</em> - boolean; Return the metadata needed to relay the transaction. (Defaults to false)</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>token_amount</em> - Amount transferred for the transaction.</li>
  <li><em>fee</em> - Integer value of the fee charged for the txn.</li>
  <li><em>multisig_txset</em> - Set of multisig transactions in the process of being signed (empty for non-multisig).</li>
  <li><em>tx_blob</em> - Raw transaction represented as hex string, if get_tx_hex is true.</li>
  <li><em>tx_hash</em> - String for the publically searchable transaction hash.</li>
  <li><em>tx_key</em> - String for the transaction key if get_tx_key is true, otherwise, blank string.</li>
  <li><em>tx_metadata</em> - Set of transaction metadata needed to relay this transfer later, if get_tx_metadata is true.</li>
  <li><em>unsigned_txset</em> - String. Set of unsigned tx for cold-signing purposes.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"transfer_token","params":{
"destinations":[{"amount":20000000000,"address":"SafextzWm72eF3ViP6tk3L14KqmRc59rPg2MzSfSh8Y8JnHfKXQ2pgbM38iqZZfLkY13FdpQJxdw5WXXJDw1iPh8b3cDNjU7ha5yu"}],"account_index":0,"priority":0,"ring_size":7,"get_tx_key": true}}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "fee": 200000000,
        "multisig_txset": "",
        "token_amount": 20000000000,
        "tx_blob": "",
        "tx_hash": "f1ffde76add463360f474dbce7ae7a69d90b732d5a7e6ea663a289087048bb2e",
        "tx_key": "f101c2065ee7401692a670a3cd06fbd99b92d640028b295496dfa209ee1b4904",
        "tx_metadata": ""
    }
}
</code></pre>
</div>

<h2 id="transfer_split"> transfer_split </h2>
<p>Same as transfer, but can split into more than one tx if necessary.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>destinations</em> - array of destinations to receive Safex:
    <ul>
      <li><em>amount</em> - unsigned int; Amount to send to each destination, in atomic units.</li>
      <li><em>address</em> - string; Destination public address.</li>
    </ul>
  </li>
  <li><em>account_index</em> - unsigned int; (Optional) Transfer from this account index. (Defaults to 0)</li>
  <li><em>subaddr_indices</em> - array of unsigned int; (Optional) Transfer from this set of subaddresses. (Defaults to 0)</li>
  <li><em>mixin</em> - unsigned int; Number of outputs from the blockchain to mix with (0 means no mixing).</li>
  <li><em>ring_size</em> - unsigned int; Sets ringsize to n (mixin + 1).</li>
  <li><em>unlock_time</em> - unsigned int; Number of blocks before the safex coins can be spent (0 to not add a lock).</li>
  <li><em>payment_id</em> - string; (Optional) Random 32-byte/64-character hex string to identify a transaction.</li>
  <li><em>get_tx_keys</em> - boolean; (Optional) Return the transaction keys after sending.</li>
  <li><em>priority</em> - unsigned int; Set a priority for the transactions. Accepted Values are: 0-3 for: default, unimportant, normal, elevated, priority.</li>
  <li><em>do_not_relay</em> - boolean; (Optional) If true, the newly created transaction will not be relayed to the safex network. (Defaults to false)</li>
  <li><em>get_tx_hex</em> - boolean; Return the transactions as hex string after sending</li>
  <li><em>new_algorithm</em> - boolean; True to use the new transaction construction algorithm, defaults to false.</li>
  <li><em>get_tx_metadata</em> - boolean; Return list of transaction metadata needed to relay the transfer later.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>tx_hash_list</em> - array of: string. The tx hashes of every transaction.</li>
  <li><em>tx_key_list</em> - array of: string. The transaction keys for every transaction.</li>
  <li><em>amount_list</em> - array of: integer. The amount transferred for every transaction.</li>
  <li><em>fee_list</em> - array of: integer. The amount of fees paid for every transaction.</li>
  <li><em>tx_blob_list</em> - array of: string. The tx as hex string for every transaction.</li>
  <li><em>tx_metadata_list</em> - array of: string. List of transaction metadata needed to relay the transactions later.</li>
  <li><em>multisig_txset</em> - string. The set of signing keys used in a multisig transaction (empty for non-multisig).</li>
  <li><em>unsigned_txset</em> - string. Set of unsigned tx for cold-signing purposes.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"transfer_split","params":{
"destinations":[{"amount":100000000000,"address":"SafextzWm72eF3ViP6tk3L14KqmRc59rPg2MzSfSh8Y8JnHfKXQ2pgbM38iqZZfLkY13FdpQJxdw5WXXJDw1iPh8b3cDNjU7ha5yu"}],"account_index":0, "subaddr_indices":[1],"priority":0,"ring_size":7,"get_tx_key": true}}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "amount_list": [
            100000000000
        ],
        "fee_list": [
            200000000
        ],
        "multisig_txset": "",
        "tx_hash_list": [
            "8095b1fd410796e3c517330bed05421a71d161e17e52e12d19bb25ad8e94c0f4"
        ]
    }
}
</code></pre>
</div>

<h2 id="transfer_token_split"> transfer_token_split </h2>
<p>Same as transfer, but can split into more than one tx if necessary.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>destinations</em> - array of destinations to receive SFT:
    <ul>
      <li><em>amount</em> - unsigned int; Amount to send to each destination, in atomic units.</li>
      <li><em>address</em> - string; Destination public address.</li>
    </ul>
  </li>
  <li><em>account_index</em> - unsigned int; (Optional) Transfer from this account index. (Defaults to 0)</li>
  <li><em>subaddr_indices</em> - array of unsigned int; (Optional) Transfer from this set of subaddresses. (Defaults to 0)</li>
  <li><em>mixin</em> - unsigned int; Number of outputs from the blockchain to mix with (0 means no mixing).</li>
  <li><em>ring_size</em> - unsigned int; Sets ringsize to n (mixin + 1).</li>
  <li><em>unlock_time</em> - unsigned int; Number of blocks before the safex coins can be spent (0 to not add a lock).</li>
  <li><em>payment_id</em> - string; (Optional) Random 32-byte/64-character hex string to identify a transaction.</li>
  <li><em>get_tx_keys</em> - boolean; (Optional) Return the transaction keys after sending.</li>
  <li><em>priority</em> - unsigned int; Set a priority for the transactions. Accepted Values are: 0-3 for: default, unimportant, normal, elevated, priority.</li>
  <li><em>do_not_relay</em> - boolean; (Optional) If true, the newly created transaction will not be relayed to the safex  network. (Defaults to false)</li>
  <li><em>get_tx_hex</em> - boolean; Return the transactions as hex string after sending</li>
  <li><em>new_algorithm</em> - boolean; True to use the new transaction construction algorithm, defaults to false.</li>
  <li><em>get_tx_metadata</em> - boolean; Return list of transaction metadata needed to relay the transfer later.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>tx_hash_list</em> - array of: string. The tx hashes of every transaction.</li>
  <li><em>tx_key_list</em> - array of: string. The transaction keys for every transaction.</li>
  <li><em>token_amount_list</em> - array of: integer. The amount transferred for every transaction.</li>
  <li><em>fee_list</em> - array of: integer. The amount of fees paid for every transaction.</li>
  <li><em>tx_blob_list</em> - array of: string. The tx as hex string for every transaction.</li>
  <li><em>tx_metadata_list</em> - array of: string. List of transaction metadata needed to relay the transactions later.</li>
  <li><em>multisig_txset</em> - string. The set of signing keys used in a multisig transaction (empty for non-multisig).</li>
  <li><em>unsigned_txset</em> - string. Set of unsigned tx for cold-signing purposes.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"transfer_token_split","params":{
"destinations":[{"amount":100000000000,"address":"SafextzWm72eF3ViP6tk3L14KqmRc59rPg2MzSfSh8Y8JnHfKXQ2pgbM38iqZZfLkY13FdpQJxdw5WXXJDw1iPh8b3cDNjU7ha5yu"}],"account_index":0, "priority":0,"ring_size":7,"get_tx_key": true}}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "fee_list": [
            405009016
        ],
        "multisig_txset": "",
        "token_amount_list": [
            10000000000
        ],
        "tx_hash_list": [
            "c6f58e54f787f7ac8d05600cea3c5045731ba3c0ba68f38d455407ebf1841151"
        ]
    }
}
</code></pre>
</div>

<h2 id="sweep_dust"> sweep_dust </h2>
<p>Send all dust outputs back to the wallet's, to make them easier to spend (and mix).</p>

<p>Alias: <em>sweep_unmixable</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>get_tx_keys</em> - boolean; (Optional) Return the transaction keys after sending.</li>
  <li><em>do_not_relay</em> - boolean; (Optional) If true, the newly created transaction will not be relayed to the safex network. (Defaults to false)</li>
  <li><em>get_tx_hex</em> - boolean; (Optional) Return the transactions as hex string after sending. (Defaults to false)</li>
  <li><em>get_tx_metadata</em> - boolean; (Optional) Return list of transaction metadata needed to relay the transfer later. (Defaults to false)</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>tx_hash_list</em> - array of: string. The tx hashes of every transaction.</li>
  <li><em>tx_key_list</em> - array of: string. The transaction keys for every transaction.</li>
  <li><em>amount_list</em> - array of: integer. The amount transferred for every transaction.</li>
  <li><em>fee_list</em> - array of: integer. The amount of fees paid for every transaction.</li>
  <li><em>tx_blob_list</em> - array of: string. The tx as hex string for every transaction.</li>
  <li><em>tx_metadata_list</em> - array of: string. List of transaction metadata needed to relay the transactions later.</li>
  <li><em>multisig_txset</em> - string. The set of signing keys used in a multisig transaction (empty for non-multisig).</li>
  <li><em>unsigned_txset</em> - string. Set of unsigned tx for cold-signing purposes.</li>
</ul>

<p>Example (In this example, <code >sweep_dust</code> returns nothing because there are no funds to sweep):</p>

<div><pre><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"sweep_dust","params":{"get_tx_keys":true}}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "multisig_txset": "",
    "unsigned_txset": ""
  }
}
</code></pre>
</div>
<h2 id="sweep_all"> sweep_all </h2>

<p>Send all unlocked balance to an address.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>address</em> - string; Destination public address.</li>
  <li><em>account_index</em> - unsigned int; Sweep transactions from this account.</li>
  <li><em>subaddr_indices</em> - array of unsigned int; (Optional) Sweep from this set of subaddresses in the account.</li>
  <li><em>priority</em> - unsigned int; (Optional) Priority for sending the sweep transfer, partially determines fee.</li>
  <li><em>mixin</em> - unsigned int; Number of outputs from the blockchain to mix with (0 means no mixing).</li>
  <li><em>ring_size</em> - unsigned int; Sets ringsize to n (mixin + 1).</li>
  <li><em>unlock_time</em> - unsigned int; Number of blocks before the safex coins can be spent (0 to not add a lock).</li>
  <li><em>payment_id</em> - string; (Optional) Random 32-byte/64-character hex string to identify a transaction.</li>
  <li><em>get_tx_keys</em> - boolean; (Optional) Return the transaction keys after sending.</li>
  <li><em>below_amount</em> - unsigned int; (Optional) Include outputs below this amount.</li>
  <li><em>do_not_relay</em> - boolean; (Optional) If true, do not relay this sweep transfer. (Defaults to false)</li>
  <li><em>get_tx_hex</em> - boolean; (Optional) return the transactions as hex encoded string. (Defaults to false)</li>
  <li><em>get_tx_metadata</em> - boolean; (Optional) return the transaction metadata as a string. (Defaults to false)</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>tx_hash_list</em> - array of: string. The tx hashes of every transaction.</li>
  <li><em>tx_key_list</em> - array of: string. The transaction keys for every transaction.</li>
  <li><em>amount_list</em> - array of: integer. The amount transferred for every transaction.</li>
  <li><em>fee_list</em> - array of: integer. The amount of fees paid for every transaction.</li>
  <li><em>tx_blob_list</em> - array of: string. The tx as hex string for every transaction.</li>
  <li><em>tx_metadata_list</em> - array of: string. List of transaction metadata needed to relay the transactions later.</li>
  <li><em>multisig_txset</em> - string. The set of signing keys used in a multisig transaction (empty for non-multisig).</li>
  <li><em>unsigned_txset</em> - string. Set of unsigned tx for cold-signing purposes.</li>
</ul>

<p>Example:</p>

<div><pre><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"sweep_all","params":{"address":"Safex5ztEZcNUScmGWJYEsPHaBPXbenyXaigRJrvrnEX6CUQjuEkgcgBomBp3cseeNLurzSzdzcThDdC7xFjPFuU2PjNFLfJH6J1E","ring_size":7,"unlock_time":0,"get_tx_keys":true}}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "amount_list": [
            99900000000
        ],
        "fee_list": [
            100000000
        ],
        "multisig_txset": "",
        "tx_hash_list": [
            "c72376ff6ad2a2b336d233d9b2dfcfea2aa9bc1d3af0e29f43005acf6862d9a2"
        ],
        "tx_key_list": [
            "fabc53fecac3052f68c378093e9f087035f9e09c938132ecea46f48a0d971c0c"
        ]
    }
}
</code></pre>
</div>

<h2 id="sweep_single"> sweep_single </h2>

<p>Send all of a specific unlocked output to an address.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>address</em> - string; Destination public address.</li>
  <li><em>account_index</em> - unsigned int; Sweep transactions from this account.</li>
  <li><em>subaddr_indices</em> - array of unsigned int; (Optional) Sweep from this set of subaddresses in the account.</li>
  <li><em>priority</em> - unsigned int; (Optional) Priority for sending the sweep transfer, partially determines fee.</li>
  <li><em>mixin</em> - unsigned int; Number of outputs from the blockchain to mix with (0 means no mixing).</li>
  <li><em>ring_size</em> - unsigned int; Sets ringsize to n (mixin + 1).</li>
  <li><em>unlock_time</em> - unsigned int; Number of blocks before the safex can be spent (0 to not add a lock).</li>
  <li><em>payment_id</em> - string; (Optional) Random 32-byte/64-character hex string to identify a transaction.</li>
  <li><em>get_tx_keys</em> - boolean; (Optional) Return the transaction keys after sending.</li>
  <li><em>key_image</em> - string; Key image of specific output to sweep.</li>
  <li><em>below_amount</em> - unsigned int; (Optional) Include outputs below this amount.</li>
  <li><em>do_not_relay</em> - boolean; (Optional) If true, do not relay this sweep transfer. (Defaults to false)</li>
  <li><em>get_tx_hex</em> - boolean; (Optional) return the transactions as hex encoded string. (Defaults to false)</li>
  <li><em>get_tx_metadata</em> - boolean; (Optional) return the transaction metadata as a string. (Defaults to false)</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>tx_hash_list</em> - array of: string. The tx hashes of every transaction.</li>
  <li><em>tx_key_list</em> - array of: string. The transaction keys for every transaction.</li>
  <li><em>amount_list</em> - array of: integer. The amount transferred for every transaction.</li>
  <li><em>fee_list</em> - array of: integer. The amount of fees paid for every transaction.</li>
  <li><em>tx_blob_list</em> - array of: string. The tx as hex string for every transaction.</li>
  <li><em>tx_metadata_list</em> - array of: string. List of transaction metadata needed to relay the transactions later.</li>
  <li><em>multisig_txset</em> - string. The set of signing keys used in a multisig transaction (empty for non-multisig).</li>
  <li><em>unsigned_txset</em> - string. Set of unsigned tx for cold-signing purposes.</li>
</ul>

<p>Example:</p>

<div><pre><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"sweep_single","params":{"address":"Safex5ztEZcNUScmGWJYEsPHaBPXbenyXaigRJrvrnEX6CUQjuEkgcgBomBp3cseeNLurzSzdzcThDdC7xFjPFuU2PjNFLfJH6J1E","ring_size":7,"unlock_time":0,,"get_tx_keys":true}}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "amount": 27126892247503,
    "fee": 14111630000,
    "multisig_txset": "",
    "tx_blob": "",
    "tx_hash": "c72376ff6ad2a2b336d233d9b2dfcfea2aa9bc1d3af0e29f43005acf6862d9a2",
    "tx_key": "",
    "tx_metadata": "",
    "unsigned_txset": ""
  }
}
</code></pre>
</div>


<h2 id="relay_tx"> relay_tx </h2>

<p>Relay a transaction previously created with <code>"do_not_relay":true</code>.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>hex</em> - string; transaction metadata returned from a <code>transfer</code> method with <code>get_tx_metadata</code> set to <code>true</code>.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>tx_hash</em> - String for the publically searchable transaction hash.</li>
</ul>

<p>Example:</p>

<div><pre><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"relay_tx","params":{"hex":"...tx_metadata..."}}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "tx_hash": "1c42dcc5672bb09bccf33fb1e9ab4a498af59a6dbd33b3d0cfb289b9e0e25fa5"
  }
}
</code></pre>
</div>


<h2 id="store"> store </h2>
<p>Save the wallet file.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs: <em>None</em>.</p>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"store"}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
  }
}
</code></pre>
</div>


<h2 id="get_payments"> get_payments </h2>

<p>Get a list of incoming payments using a given payment id.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>payment_id</em> - string; Payment ID used to find the payments (16 characters hex).</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>payments</em> - list of:
    <ul>
      <li><em>payment_id</em> - string; Payment ID matching the input parameter.</li>
      <li><em>tx_hash</em> - string; Transaction hash used as the transaction ID.</li>
      <li><em>amount</em> - unsigned int; Amount for this payment.</li>
      <li><em>block_height</em> - unsigned int; Height of the block that first confirmed this payment.</li>
      <li><em>unlock_time</em> - unsigned int; Time (in block height) until this payment is safe to spend.</li>
      <li><em>subaddr_index</em> - subaddress index:
        <ul>
          <li><em>major</em> - unsigned int; Account index for the subaddress.</li>
          <li><em>minor</em> - unsigned int; Index of the subaddress in the account.</li>
        </ul>
      </li>
      <li><em>address</em> - string; Address receiving the payment; Base58 representation of the public keys.</li>
    </ul>
  </li>
</ul>

<p>Example:</p>

<div><pre><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_payments","params":{"payment_id":"a1b2c3d4e5f61234"}}' -H 'Content-Type: application/json'
{
  "id": 0,
  "jsonrpc": "2.0",
  "result": {
    "payments": [
      {
        "address": "SafextzWd5wWCRhgUEU4FVJjBkNS9sarNpbexP6YfZgDYv3bcSVwCZtm9PWnpkoRiifC3uMQJS9ihFmNTbUXr2eWgY7LUMiPBHFgq",
        "amount": 1500000000000,
        "block_height": 41108,
        "payment_id": "a1b2c3d4e5f61234",
        "subaddr_index": {
          "major": 0,
          "minor": 0
        },
        "token_amount": 0,
        "token_transaction": false,
        "tx_hash": "0b2c5b715d5089b052789b53185721605bd2c336d6a2c011a120089b648b22b6",
        "unlock_time": 0
      }
    ]
  }
}
</code></pre>
</div>

<h2 id="get_bulk_payments"> get_bulk_payments </h2>

<p>Get a list of incoming payments using a given payment id, or a list of payments ids, from a given height. This method is the preferred method over <code class="highlighter-rouge">get_payments</code> because it has the same functionality but is more extendable. Either is fine for looking up transactions by a single payment ID.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>payment_ids</em> - array of: string; Payment IDs used to find the payments (16 characters hex).</li>
  <li><em>min_block_height</em> - unsigned int; The block height at which to start looking for payments.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>payments</em> - list of:
    <ul>
      <li><em>payment_id</em> - string; Payment ID matching one of the input IDs.</li>
      <li><em>tx_hash</em> - string; Transaction hash used as the transaction ID.</li>
      <li><em>amount</em> - unsigned int; Amount for this payment.</li>
      <li><em>token_amount</em> - unsigned int; Token amount for this payment.</li>
      <li><em>token_transaction</em> - bool; Does transaction contains tokens.</li>
      <li><em>block_height</em> - unsigned int; Height of the block that first confirmed this payment.</li>
      <li><em>unlock_time</em> - unsigned int; Time (in block height) until this payment is safe to spend.</li>
      <li><em>subaddr_index</em> - subaddress index:
        <ul>
          <li><em>major</em> - unsigned int; Account index for the subaddress.</li>
          <li><em>minor</em> - unsigned int; Index of the subaddress in the account.</li>
        </ul>
      </li>
      <li><em>address</em> - string; Address receiving the payment; Base58 representation of the public keys.</li>
    </ul>
  </li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_bulk_payments","params":{"payment_ids":["52cf9717af42a7002a40e9ed09c383248fce78da9c6652fc9f28a5ddac9c0069"],"min_block_height":"120000"}}' -H 'Content-Type: application/json'
{
  "id": 0,
  "jsonrpc": "2.0",
  "result": {
    "payments": [
      {
        "address": "SafextzWd5wWCRhgUEU4FVJjBkNS9sarNpbexP6YfZgDYv3bcSVwCZtm9PWnpkoRiifC3uMQJS9ihFmNTbUXr2eWgY7LUMiPBHFgq",
        "amount": 500000000000,
        "block_height": 41104,
        "payment_id": "52cf9717af42a7002a40e9ed09c383248fce78da9c6652fc9f28a5ddac9c0069",
        "subaddr_index": {
          "major": 0,
          "minor": 0
        },
        "token_amount": 0,
        "token_transaction": false,
        "tx_hash": "f387b9de42801795061113e072cc9be2c41af3f88141588b432c9473ab70617f",
        "unlock_time": 0
      },
      {
        "address": "SafextzWd5wWCRhgUEU4FVJjBkNS9sarNpbexP6YfZgDYv3bcSVwCZtm9PWnpkoRiifC3uMQJS9ihFmNTbUXr2eWgY7LUMiPBHFgq",
        "amount": 250000000000,
        "block_height": 41104,
        "payment_id": "52cf9717af42a7002a40e9ed09c383248fce78da9c6652fc9f28a5ddac9c0069",
        "subaddr_index": {
          "major": 0,
          "minor": 0
        },
        "token_amount": 0,
        "token_transaction": false,
        "tx_hash": "3db35a20cdbc215af901087258a7f14d361731ace99d5f927e89fdf87b96c8a2",
        "unlock_time": 0
      }
    ]
  }
}
</code></pre>
</div>


<h2 id="incoming_transfers"> incoming_transfers </h2>

<p>Return a list of incoming transfers to the wallet.</p>

<p>Inputs:</p>

<ul>
  <li><em>transfer_type</em> - string; "all": all the transfers, "available": only transfers which are not yet spent, OR "unavailable": only transfers which are already spent.</li>
  <li><em>account_index</em> - unsigned int; (Optional) Return transfers for this account. (defaults to 0)</li>
  <li><em>subaddr_indices</em> - array of unsigned int; (Optional) Return transfers sent to these subaddresses.</li>
  <li><em>verbose</em> - boolean; (Optional) Enable verbose output, return key image if true.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>transfers</em> - list of:
    <ul>
      <li><em>amount</em> - unsigned int; Amount of this transfer.</li>
      <li><em>global_index</em> - unsigned int; Mostly internal use, can be ignored by most users.</li>
      <li><em>key_image</em> - string; Key image for the incoming transfer's unspent output (empty unless verbose is true).</li>
      <li><em>spent</em> - boolean; Indicates if this transfer has been spent.</li>
      <li><em>subaddr_index</em> - unsigned int; Subaddress index for incoming transfer.</li>
      <li><em>tx_hash</em> - string; Several incoming transfers may share the same hash if they were in the same transaction.</li>
      <li><em>tx_size</em> - unsigned int; Size of transaction in bytes.</li>
    </ul>
  </li>
</ul>

<p>Example, get available transfers:</p>

<div><pre><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"incoming_transfers","params":{"transfer_type":"available","account_index":0,"subaddr_indices":[3],"verbose":true}}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "transfers": [
            {
                "amount": 100000000000,
                "global_index": 9094,
                "key_image": "34dba56b1f92950fe2d84b7e8c8d1503f7bd2e6ede19ba615d393f867d6f994f",
                "spent": true,
                "subaddr_index": 1,
                "token_amount": 0,
                "token_transaction": false,
                "tx_hash": "34c013a842c68050491a2805b9ef71ab84e8beb33a7f9823d145e8871bc9b869",
                "tx_size": 394
            },
            {
                "amount": 0,
                "global_index": 1887,
                "key_image": "8e9f102d74344fa287a21440e8ec326536af17460f3a47bdcbdc867f5530dec9",
                "spent": false,
                "subaddr_index": 1,
                "token_amount": 100000000000,
                "token_transaction": true,
                "tx_hash": "7831d09265def2c467dfe577dafa497abbb09de192e481cb075ed9f1458031b9",
                "tx_size": 464
            },
            {
                "amount": 900000000,
                "global_index": 9976,
                "key_image": "62f44a71a42b1617fe432cc266036338999008e623ec80b879e94f3054d38f45",
                "spent": false,
                "subaddr_index": 0,
                "token_amount": 0,
                "token_transaction": false,
                "tx_hash": "f2b4a63c1cac5259e4ddedbc76ff98198979b2dd9f282d6ab39fee6cb2bb238b",
                "tx_size": 206
            }
        ]
    }
}
</code></pre>
</div>


<h2 id="query_key"> query_key </h2>

<p>Return the spend or view private key.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>key_type</em> - string; Which key to retrieve: "mnemonic" - the mnemonic seed (older wallets do not have one) OR "view_key" - the view key</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>key</em> - string; The view key will be hex encoded, while the mnemonic will be a string of words.</li>
</ul>

<p>Example (Query view key):</p>

<div><pre><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"query_key","params":{"key_type":"view_key"}}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "key": "e432a28a3dd8eff21fbc935d4048a66e9d995537abb12ed79b523fa0e39e260c"
    }
}
</code></pre>
</div>

<p>Example (Query mnemonic key):</p>

<div><pre><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"query_key","params":{"key_type":"mnemonic"}}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "key": "neutral virtual shackles imbalance quick library camp ...."
    }
}
</code></pre>
</div>

<h2 id="make_integrated_address"> make_integrated_address </h2>

<p>Make an integrated address from the wallet address and a payment id.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>standard_address</em> - string; (Optional, defaults to primary address) Destination public address.</li>
  <li><em>payment_id</em> - string; (Optional, defaults to a random ID) 16 characters hex encoded.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>integrated_address</em> - string</li>
  <li><em>payment_id</em> - string; hex encoded;</li>
</ul>

<p>Example (Payment ID is empty, use a random ID):</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"make_integrated_address","params":{"standard_address":"Safex5ytKP518TZ4rv3bqoVvapwHdcAsoKjQv1uSBnAuCKUeFtokCgZEiY9zDrBKC3PTbnYdZkUUnMQGSgod3BUoeDoU6ddWXhz3M"}}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "integrated_address": "Safexizb4NCZ7fqg16S8Fhcud2UH7SvHUN9btteJVpfiWpPTzRYyNbdisRQLRLJNoNJV25RVLr8MwQzuGrCuoNKFCX7qwgpPDGF8DYekmzH4oTC88",
        "payment_id": "39642b24ba78c1ad"
    }
}
</code></pre>
</div>

<h2 id="split_integrated_address"> split_integrated_address </h2>

<p>Retrieve the standard address and payment id corresponding to an integrated address.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>integrated_address</em> - string</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>is_subaddress</em> - boolean; States if the address is a subaddress</li>
  <li><em>payment</em> - string; hex encoded</li>
  <li><em>standard_address</em> - string</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"split_integrated_address","params":{"integrated_address": "Safexizb4NCZ7fqg16S8Fhcud2UH7SvHUN9btteJVpfiWpPTzRYyNbdisRQLRLJNoNJV25RVLr8MwQzuGrCuoNKFCX7qwgpPDGF8DYekmzH4oTC88"}}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "is_subaddress": false,
        "payment_id": "39642b24ba78c1ad",
        "standard_address": "Safex5ytKP518TZ4rv3bqoVvapwHdcAsoKjQv1uSBnAuCKUeFtokCgZEiY9zDrBKC3PTbnYdZkUUnMQGSgod3BUoeDoU6ddWXhz3M"
    }
}
</code></pre>
</div>

<h2 id="stop_wallet"> stop_wallet </h2>

<p>Stops the wallet, storing the current state.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs: <em>None</em>.</p>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"stop_wallet"}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
  }
}
</code></pre>
</div>


<h2 id="rescan_blockchain"> rescan_blockchain </h2>

<p>Rescan the blockchain from scratch, losing any information which can not be recovered from the blockchain itself.<br />
This includes destination addresses, tx secret keys, tx notes, etc.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs: <em>None</em>.</p>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"rescan_blockchain"}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
  }
}
</code></pre>
</div>

<h2 id="set_tx_notes"> set_tx_notes </h2>
<p>Set arbitrary string notes for transactions.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>txids</em> - array of string; transaction ids</li>
  <li><em>notes</em> - array of string; notes for the transactions</li>
</ul>

<p>Outputs: <em>None</em>.</p>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"set_tx_notes","params":{"txids":["53ef80bee59294f86618b85421c321a7841272cf6e5ab01e111fa3bf8a6f55a8"],"notes":["This is an example"]}}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
  }
}
</code></pre>
</div>

<h2 id="get_tx_notes"> get_tx_notes </h2>

<p>Get string notes for transactions.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>txids</em> - array of string; transaction ids</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>notes</em> - array of string; notes for the transactions</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_tx_notes","params":{"txids":["53ef80bee59294f86618b85421c321a7841272cf6e5ab01e111fa3bf8a6f55a8"]}}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "notes": [
            "This is an example"
        ]
    }
}
</code></pre>
</div>

<h2 id="set_attribute"> set_attribute </h2>

<p>Set arbitrary attribute.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>key</em> - string; attribute name</li>
  <li><em>value</em> - string; attribute value</li>
</ul>

<p>Outputs: <em>None</em>.</p>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"set_attribute","params":{"key":"my_attribute","value":"my_value"}}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
  }
}
</code></pre>
</div>

<h2 id="get_attribute"> get_attribute </h2>

<p>Get attribute value by name.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>key</em> - string; attribute name</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>value</em> - string; attribute value</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_attribute","params":{"key":"my_attribute"}}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "value": "my_value"
  }
}
</code></pre>
</div>

<h2 id="get_tx_key"> get_tx_key </h2>

<p>Get transaction secret key from transaction id.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>txid</em> - string; transaction id.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>tx_key</em> - string; transaction secret key.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_tx_key","params":{"txid":"370ae37b41755fa34cf88ad79b39ab4bd6ebe75f215223d6e32842cdbf791624"}}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "tx_key": "ddb82198ddd90ad4fea752c588f0da462b801522919c88774870b37b0899d205"
  }
}
</code></pre>
</div>

<h2 id="check_tx_key"> check_tx_key </h2>

<p>Check a transaction in the blockchain with its secret key.</p>
<p>NOTE: Response will often have Safex cash value even if transaction is token transaction. Safex cash value is linked with fee. </p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>txid</em> - string; transaction id.</li>
  <li><em>tx_key</em> - string; transaction secret key.</li>
  <li><em>address</em> - string; destination public address of the transaction.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>confirmations</em> - unsigned int; Number of block mined after the one with the transaction.</li>
  <li><em>in_pool</em> - boolean; States if the transaction is still in pool or has been added to a block.</li>
  <li><em>received</em> - unsigned int; Amount of Safex the transaction.</li>
  <li><em>received_tokens</em> - unsigned int; Amount SFT of the transaction.</li>
  <li><em>token_transaction</em> - bool; Is token transaction.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"check_tx_key","params":{"txid":"19d5089f9469db3d90aca9024dfcb17ce94b948300101c8345a5e9f7257353be","tx_key":"feba662cf8fb6d0d0da18fc9b70ab28e01cc76311278fdd7fe7ab16360762b06","address":"7BnERTpvL5MbCLtj5n9No7J5oE5hHiB3tVCK5cjSvCsYWD2WRJLFuWeKTLiXo5QJqt2ZwUaLy2Vh1Ad51K7FNgqcHgjW85o"}}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "confirmations": 695,
        "in_pool": false,
        "received": 99800000000,
        "received_tokens": 890000000000,
        "token_transaction": true
    }
}
</code></pre>
</div>

<h2 id="get_tx_proof"> get_tx_proof </h2>

<p>Get transaction signature to prove it.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>txid</em> - string; transaction id.</li>
  <li><em>address</em> - string; destination public address of the transaction.</li>
  <li><em>message</em> - string; (Optional) add a message to the signature to further authenticate the prooving process.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>signature</em> - string; transaction signature.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_tx_proof","params":{"txid":"6fe3d7f2713aaeaaedf82a9ed91b3185d75642c88c6fc733d5b13022d1cbf4b2","address":"SafextzUTFwxzj4MGL6Ah496ihRo7AUuJfgdBewqeK5D6PC6LrJF5DbdJJ9nc39eSS3GD7Tk7sL5gYnHX6MJDrMJJYPRxePoCU62P"}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "signature": "OutProofV1hZvSzZtRTPZBJkSfgUuhwoAvpECgHjbbpbJrmmA28ZCQ4VdfLhhzWZ3NuvqqS6EKDyAmWVeKciYscjGD73iYU6EUDoUEqLW9ZKGNzRnSeTksuRHQpD4GBAEviTfG1kDp8f2v"
    }
}
</code></pre>
</div>

<h2 id="check_tx_proof"> check_tx_proof </h2>

<p>Prove a transaction by checking its signature.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>txid</em> - string; transaction id.</li>
  <li><em>address</em> - string; destination public address of the transaction.</li>
  <li><em>message</em> - string; (Optional) Should be the same message used in <code class="highlighter-rouge">get_tx_proof</code>.</li>
  <li><em>signature</em> - string; transaction signature to confirm.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>confirmations</em> - unsigned int; Number of block mined after the one with the transaction.</li>
  <li><em>good</em> - boolean; States if the inputs proves the transaction.</li>
  <li><em>in_pool</em> - boolean; States if the transaction is still in pool or has been added to a block.</li>
  <li><em>received</em> - unsigned int; Amount of the transaction.</li>
  <li><em>token_received</em> - unsigned int; Amount of the transaction.</li>
</ul>

<p>In the example below, the transaction has been proven:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"check_tx_proof","params":{"txid":"6fe3d7f2713aaeaaedf82a9ed91b3185d75642c88c6fc733d5b13022d1cbf4b2","address":"SafextzUTFwxzj4MGL6Ah496ihRo7AUuJfgdBewqeK5D6PC6LrJF5DbdJJ9nc39eSS3GD7Tk7sL5gYnHX6MJDrMJJYPRxePoCU62P","message":"this is my transaction","signature":"OutProofV1hZvSzZtRTPZBJkSfgUuhwoAvpECgHjbbpbJrmmA28ZCQC2VDtD6EntH5j2r1ysUPJ96cUyUBUDQXcfgxjDdBeWPA5DhWNfo2oiU7Mwhdin23bV9nmocQwdZudGaejH5sNaoJ"}}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "confirmations": 724,
        "good": true,
        "in_pool": false,
        "received": 0,
        "received_tokens": 100000000000,
        "token_transaction": true
    }
}
</code></pre>
</div>

<h2 id="get_spend_proof"> get_spend_proof </h2>

<p>Generate a signature to prove a spend. Unlike proving a transaction, it does not requires the destination public address.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>txid</em> - string; transaction id.</li>
  <li><em>message</em> - string; (Optional) add a message to the signature to further authenticate the prooving process.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>signature</em> - string; spend signature.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_spend_proof","params":{"txid":"6fe3d7f2713aaeaaedf82a9ed91b3185d75642c88c6fc733d5b13022d1cbf4b2"}}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "signature": "SpendProofV13r7B7u6TrjWVzaDkT3p6KEM1cfHYwb4GoMUoyvT5i8uaLJxu1LNSFPHXNcFg4jwCmiARd2kc1SUnP5GSCcfSim9L7KjZRE3TXKdF58z3cH8NYM29mhxeNS8BFFJchnWDpabxDez92mJLH4N5MFwvnA5JbEBM4RsMdaVJHUPfG17Z2n6gQXSLGQLQc3oJwxV9N3T9TieGFtVPkPiX5GetEYQaCk7yVKMhXVww3Bt9jQEig3nBEBaPM3n6dH41F94bDKKKRnAHP9gP9fUja8W94bJCoXyVvoin5kTZSA8Pm1FSGr8UHJUva6ghewJoJi9Q4ZBNJt5QHEU72eHG9oDBw6CT2uUJ3yicCZDi2XxL3fcZpshDvXeCbEgcGTZCaf8BYJGa3xrrzyyWh98VdX83wpaQX2nz7nVWGM9GCL6E76B4sCnMyLYkReFXgfvSBPNvSmkZcC48hDvaxwQsi28QemUirMwxsPDpvZUnKXAnGzYX1H5M4zFZvEKgUgKHh4H1TpnfEV4uXf2Zvfw9"
    }
}
}
</code></pre>
</div>

<h2 id="check_spend_proof"> check_spend_proof </h2>

<p>Prove a spend using a signature. Unlike proving a transaction, it does not requires the destination public address.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>txid</em> - string; transaction id.</li>
  <li><em>message</em> - string; (Optional) Should be the same message used in <code class="highlighter-rouge">get_spend_proof</code>.</li>
  <li><em>signature</em> - string; spend signature to confirm.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>good</em> - boolean; States if the inputs proves the spend.</li>
</ul>

<p>In the example below, the spend has been proven:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"check_spend_proof","params":{"txid":"6fe3d7f2713aaeaaedf82a9ed91b3185d75642c88c6fc733d5b13022d1cbf4b2"."signature":"SpendProofV13r7B7u6TrjWVzaDkT3p6KEM1cfHYwb4GoMUoyvT5i8uaLJxu1LNSFPHXNcFg4jwCmiARd2kc1SUnP5GSCcfSim9L7KjZRE3TXKdF58z3cH8NYM29mhxeNS8BFFJchnWDpabxDez92mJLH4N5MFwvnA5JbEBM4RsMdaVJHUPfG17Z2n6gQXSLGQLQc3oJwxV9N3T9TieGFtVPkPiX5GetEYQaCk7yVKMhXVww3Bt9jQEig3nBEBaPM3n6dH41F94bDKKKRnAHP9gP9fUja8W94bJCoXyVvoin5kTZSA8Pm1FSGr8UHJUva6ghewJoJi9Q4ZBNJt5QHEU72eHG9oDBw6CT2uUJ3yicCZDi2XxL3fcZpshDvXeCbEgcGTZCaf8BYJGa3xrrzyyWh98VdX83wpaQX2nz7nVWGM9GCL6E76B4sCnMyLYkReFXgfvSBPNvSmkZcC48hDvaxwQsi28QemUirMwxsPDpvZUnKXAnGzYX1H5M4zFZvEKgUgKHh4H1TpnfEV4uXf2Zvfw9"}}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "good": true
  }
}
</code></pre>
</div>

<p>In the example below, the wrong message is used, avoiding the spend to be proved:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"check_spend_proof","params":{"txid":"6fe3d7f2713aaeaaedf82a9ed91b3185d75642c88c6fc733d5b13022d1cbf4b2","message":"wrong message","signature":"SpendProofV13r7B7u6TrjWVzaDkT3p6KEM1cfHYwb4GoMUoyvT5i8uaLJxu1LNSFPHXNcFg4jwCmiARd2kc1SUnP5GSCcfSim9L7KjZRE3TXKdF58z3cH8NYM29mhxeNS8BFFJchnWDpabxDez92mJLH4N5MFwvnA5JbEBM4RsMdaVJHUPfG17Z2n6gQXSLGQLQc3oJwxV9N3T9TieGFtVPkPiX5GetEYQaCk7yVKMhXVww3Bt9jQEig3nBEBaPM3n6dH41F94bDKKKRnAHP9gP9fUja8W94bJCoXyVvoin5kTZSA8Pm1FSGr8UHJUva6ghewJoJi9Q4ZBNJt5QHEU72eHG9oDBw6CT2uUJ3yicCZDi2XxL3fcZpshDvXeCbEgcGTZCaf8BYJGa3xrrzyyWh98VdX83wpaQX2nz7nVWGM9GCL6E76B4sCnMyLYkReFXgfvSBPNvSmkZcC48hDvaxwQsi28QemUirMwxsPDpvZUnKXAnGzYX1H5M4zFZvEKgUgKHh4H1TpnfEV4uXf2Zvfw9"}}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "good": false
  }
}
</code></pre>
</div>


<h2 id="get_reserve_proof"> get_reserve_proof </h2>

<p>Generate a signature to prove of an available amount in a wallet.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>all</em> - boolean; Proves all wallet balance to be disposable.</li>
  <li><em>account_index</em> - unsigned int; Specify the account from witch to prove reserve. (ignored if <code class="highlighter-rouge">all</code> is set to true)</li>
  <li><em>amount</em> - unsigned int; Amount in atomic units to prove the account has for reserve. (ignored if <code class="highlighter-rouge">all</code> is set to true)</li>
  <li><em>token</em> - bool; Is reserve proof refering to token or cash amount </li>
  <li><em>message</em> - string; (Optional) add a message to the signature to further authenticate the prooving process.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>signature</em> - string; reserve signature.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_reserve_proof","params":{"all":false,"account_index":0,"amount":1000000000000, "token":false}}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "signature": "ReserveProofV11BZ23sBt9sZJeGccf84mzyAmNCP3KzYbE1111112VKmH111118P3RrxB9rdmEoxmFLEgDxAsSZykvhngF5aGAQywCyiqoThmPWw1BveKxXPPpzA75QwyZUAX4R3UFCQnNSX2QP7Rvd6CrshS6qGFt1hiFu6wt8UdPPRsDZFTCkghNKZXLB6pYjgpjHfKbMQV7TGa1d1D9YuokXZ7YiNYe1YA7ETg3MuwuDwh2cdA4mHv9XVRqcgeV1GiKUKwxdWUBpjbVJwr86DZ3yrkxMi6HfSLtDD9YeN5SALd3hiBcUHwwhZv9uTbP2dSmm4BqachDWeFqfty2mGjw3wBJT7DE5bs79rM59yePUChFyYoYqjZ7Yfp3z4RYU4dweuR6ayUC1Bw4fcHMQWe89s7qCQVdmY5YcWVLk1TrnYMgeLP21c18PAuiDTqybu3L3HkUpbEYFMWzD5LcAQqUfaFT8PFUUv68Wqea4d9HvSuc5BSqbGod7Dh2vgLZQyZfPZDDAVY9KHVp4boT1o"
    }
}
</code></pre>
</div>


<h2 id="check_reserve_proof"> check_reserve_proof </h2>

<p>Proves a wallet has a disposable reserve using a signature.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>address</em> - string; Public address of the wallet.</li>
  <li><em>message</em> - string; (Optional) Should be the same message used in <code class="highlighter-rouge">get_reserve_proof</code>.</li>
  <li><em>signature</em> - string; reserve signature to confirm.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>good</em> - boolean; States if the inputs proves the reserve.</li>
  <li><em>total</em> - unsigned int; Total cash inputs reserved.</li>
  <li><em>spent</em> - unsigned int; Spent cash inputs.</li>
  <li><em>token_total</em> - unsigned int; Total token inputs reserved.</li>
  <li><em>token_spent</em> - unsigned int; Spent token inputs reserved.</li>
</ul>

<p>In the example below, the reserve has been proven:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"check_reserve_proof","params":{"address":"Safex5ztEZcNUScmGWJYEsPHaBPXbenyXaigRJrvrnEX6CUQjuEkgcgBomBp3cseeNLurzSzdzcThDdC7xFjPFuU2PjNFLfJH6J1E","signature":"ReserveProofV11BZ23sBt9sZJeGccf84mzyAmNCP3KzYbE1111112VKmH111118P3RrxB9rdmEoxmFLEgDxAsSZykvhngF5aGAQywCyiqoThmPWw1BveKxXPPpzA75QwyZUAX4R3UFCQnNSX2QP7Rvd6CrshS6qGFt1hiFu6wt8UdPPRsDZFTCkghNKZXLB6pYjgpjHfKbMQV7TGa1d1DARjjhyTzc5UKvgYeqrisVZRqyJyHksyXdiRE4TJyiRhpBx4vGuPMKRvndKwBS1vxZJe75DVHAyu3uQ8P5v3dkWfoxTDW8hg2aPfXD7Qfjt7yX7DWWKsB9mXjUvyXCc1dqM6rnFGaUQMu84B7aBB8992bXM1o3o77X3NHrXpwrw8xozZFf3pLN6B4t1Bw4fcHMQWe89s7qCQVdmY5YcWVLk1TrnYMgeLP21c18PAuiDSPNMHsgW8N7y8b72j4VtqUdiY1xX8vzXCm6tkgJDMrTHvXdWxTBtdXsmbHPTugn4AsGVqeKNcniXSEujsYu6orDy7"}}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "good": true,
        "spent": 0,
        "token_spent": 0,
        "token_total": 0,
        "total": 1000000000000
    }
}
</code></pre>
</div>

<h2 id="get_transfers"> get_transfers </h2>


<p>Returns a list of transfers.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>in</em> - boolean; (Optional) Include incoming transfers.</li>
  <li><em>out</em> - boolean; (Optional) Include outgoing transfers.</li>
  <li><em>pending</em> - boolean; (Optional) Include pending transfers.</li>
  <li><em>failed</em> - boolean; (Optional) Include failed transfers.</li>
  <li><em>pool</em> - boolean; (Optional) Include transfers from the daemon's transaction pool.</li>
  <li><em>filter_by_height</em> - boolean; (Optional) Filter transfers by block height.</li>
  <li><em>min_height</em> - unsigned int; (Optional) Minimum block height to scan for transfers, if filtering by height is enabled.</li>
  <li><em>max_height</em> - unsigned int; (Opional) Maximum block height to scan for transfers, if filtering by height is enabled (defaults to max block height).</li>
  <li><em>account_index</em> - unsigned int; (Optional) Index of the account to query for transfers. (defaults to 0)</li>
  <li><em>subaddr_indices</em> - array of unsigned int; (Optional) List of subaddress indices to query for transfers. (defaults to 0)</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>in</em> array of transfers:
    <ul>
      <li><em>address</em> - string; Public address of the transfer.</li>
      <li><em>amount</em> - unsigned int; Cash amount transferred.</li>
      <li><em>token_amount</em> - unsigned int; Token amount transferred.</li>
      <li><em>token_transaction</em> - boolean; Indicating if transaction has any tokens included.</li>
      <li><em>confirmations</em> - unsigned int; Number of block mined since the block containing this transaction (or block height at which the transaction should be added to a block if not yet confirmed).</li>
      <li><em>double_spend_seen</em> - boolean; True if the key image(s) for the transfer have been seen before.</li>
      <li><em>fee</em> - unsigned int; Transaction fee for this transfer.</li>
      <li><em>height</em> - unsigned int; Height of the first block that confirmed this transfer (0 if not mined yet).</li>
      <li><em>note</em> - string; Note about this transfer.</li>
      <li><em>payment_id</em> - string; Payment ID for this transfer.</li>
      <li><em>subaddr_index</em> - JSON object containing the major &amp; minor subaddress index:
        <ul>
          <li><em>major</em> - unsigned int; Account index for the subaddress.</li>
          <li><em>minor</em> - unsigned int; Index of the subaddress under the account.</li>
        </ul>
      </li>
      <li><em>suggested_confirmations_threshold</em> - unsigned int; Estimation of the confirmations needed for the transaction to be included in a block.</li>
      <li><em>timestamp</em> - unsigned int; POSIX timestamp for when this transfer was first confirmed in a block (or timestamp submission if not mined yet).</li>
      <li><em>txid</em> - string; Transaction ID for this transfer.</li>
      <li><em>type</em> - string; Transfer type: "in"</li>
      <li><em>unlock_time</em> - unsigned int; Number of blocks until transfer is safely spendable.</li>
    </ul>
  </li>
  <li><em>out</em> array of transfers (see above).</li>
  <li><em>pending</em> array of transfers (see above).</li>
  <li><em>failed</em> array of transfers (see above).</li>
  <li><em>pool</em> array of transfers (see above).</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_transfers","params":{"in":true,"account_index":1}}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": 
    {
        "in": 
        [
            {
                "address": "Safex5ztEZcNUScmGWJYEsPHaBPXbenyXaigRJrvrnEX6CUQjuEkgcgBomBp3cseeNLurzSzdzcThDdC7xFjPFuU2PjNFLfJH6J1E",
                "amount": 0,
                "double_spend_seen": false,
                "fee": 18446743473909551616,
                "height": 68002,
                "note": "",
                "payment_id": "a25cc40d8d06aaa7ca0e505809f2d7cf562808565e251e1851f9893754ac5cda",
                "subaddr_index": {
                    "major": 0,
                    "minor": 0
                },
                "timestamp": 1545311628,
                "token_amount": 100000000000,
                "token_transaction": true,
                "txid": "a7ffbf0a85a9eff8cdc88601b63a68a72ffc44ecffc48ae34446e49a77de0e36",
                "type": "in",
                "unlock_time": 0
            }
    	]
  }
}
</code></pre>
</div>

<h2 id="get_transfer_by_txid"> get_transfer_by_txid </h2>

<p>Show information about a transfer to/from this address.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>txid</em> - string; Transaction ID used to find the transfer.</li>
  <li><em>account_index</em> - unsigned int; (Optional) Index of the account to query for the transfer.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>transfer</em> - JSON object containing payment information:
    <ul>
      <li><em>address</em> - string; Address that transferred the funds. Base58 representation of the public keys.</li>
      <li><em>amount</em> - unsigned int; Cash amount of this transfer.</li>
      <li><em>token_amount</em> - unsigned int; Token amount transferred.</li>
      <li><em>token_transaction</em> - boolean; Indicating if transaction has any tokens included.</li>
      <li><em>confirmations</em> - unsigned int; Number of block mined since the block containing this transaction (or block height at which the transaction should be added to a block if not yet confirmed).</li>
      <li><em>destinations</em> - array of JSON objects containing transfer destinations:
        <ul>
          <li><em>amount</em> - unsigned int; Amount transferred to this destination.</li>
          <li><em>address</em> - string; Address for this destination. Base58 representation of the public keys.</li>
        </ul>
      </li>
      <li><em>double_spend_seen</em> - boolean; True if the key image(s) for the transfer have been seen before.</li>
      <li><em>fee</em> - unsigned int; Transaction fee for this transfer.</li>
      <li><em>height</em> - unsigned int; Height of the first block that confirmed this transfer.</li>
      <li><em>note</em> - string; Note about this transfer.</li>
      <li><em>payment_id</em> - string; Payment ID for this transfer.</li>
      <li><em>subaddr_index</em> - JSON object containing the major &amp; minor subaddress index:
        <ul>
          <li><em>major</em> - unsigned int; Account index for the subaddress.</li>
          <li><em>minor</em> - unsigned int; Index of the subaddress under the account.</li>
        </ul>
      </li>
      <li><em>suggested_confirmations_threshold</em> - unsigned int; Estimation of the confirmations needed for the transaction to be included in a block.</li>
      <li><em>timestamp</em> - unsigned int; POSIX timestamp for the block that confirmed this transfer (or timestamp submission if not mined yet).</li>
      <li><em>txid</em> - string; Transaction ID of this transfer (same as input TXID).</li>
      <li><em>type</em> - string; Type of transfer, one of the following: "in", "out", "pending", "failed", "pool"</li>
      <li><em>unlock_time</em> - unsigned int; Number of blocks until transfer is safely spendable.</li>
    </ul>
  </li>
</ul>

<p>Example:</p>

<div><pre><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_transfer_by_txid","params":{"txid":"a7ffbf0a85a9eff8cdc88601b63a68a72ffc44ecffc48ae34446e49a77de0e36"}}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "transfer": {
            "address": "Safex5ztEZcNUScmGWJYEsPHaBPXbenyXaigRJrvrnEX6CUQjuEkgcgBomBp3cseeNLurzSzdzcThDdC7xFjPFuU2PjNFLfJH6J1E",
            "amount": 0,
            "double_spend_seen": false,
            "fee": 18446743473909551616,
            "height": 68002,
            "note": "",
            "payment_id": "a25cc40d8d06aaa7ca0e505809f2d7cf562808565e251e1851f9893754ac5cda",
            "subaddr_index": {
                "major": 0,
                "minor": 0
            },
            "timestamp": 1545311628,
            "token_amount": 100000000000,
            "token_transaction": true,
            "txid": "a7ffbf0a85a9eff8cdc88601b63a68a72ffc44ecffc48ae34446e49a77de0e36",
            "type": "in",
            "unlock_time": 0
        }
  }
}
</code></pre>
</div>

<h2 id="sign"> sign </h2>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>data</em> - string; Anything you need to sign.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>signature</em> - string; Signature generated against the "data" and the account public address.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"sign","params":{"data":"This is sample data to be signed"}}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "signature": "SigV13pC9tBkEHhiXfdt6er8SJBRjPu38hiftcR8bntTuHL1ZFym9LpMhyhsNVQz2DDy9vp52DSSWMvgw7JkHSeSumayz"
    }
}
</code></pre>
</div>

<h2 id="verify"> verify </h2>

<p>Verify a signature on a string.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>data</em> - string; What should have been signed.</li>
  <li><em>address</em> - string; Public address of the wallet used to <code class="highlighter-rouge">sign</code> the data.</li>
  <li><em>signature</em> - string; signature generated by <code class="highlighter-rouge">sign</code> method.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>good</em> - boolean;</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"verify","params":{"data":"This is sample data to be signed","address":"Safex5ztEZcNUScmGWJYEsPHaBPXbenyXaigRJrvrnEX6CUQjuEkgcgBomBp3cseeNLurzSzdzcThDdC7xFjPFuU2PjNFLfJH6J1E","signature":"SigV13pC9tBkEHhiXfdt6er8SJBRjPu38hiftcR8bntTuHL1ZFym9LpMhyhsNVQz2DDy9vp52DSSWMvgw7JkHSeSumayz"}}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "good": true
  }
}
</code></pre>
</div>

<h2 id="export_key_images"> export_key_images </h2>

<p>Export a signed set of key images.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs:</p>

<ul>
  <li><em>signed_key_images</em> - array of signed key images:
    <ul>
      <li><em>key_image</em> - string;</li>
      <li><em>signature</em> - string;</li>
    </ul>
  </li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"export_key_images"}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "signed_key_images": [
            {
                "key_image": "db5ca195f5ae0aebb1a21a0744763e922a10f677a6e07ac587d1df8809195de8",
                "signature": "0c3c14e23e893f3f98d8c8f95605a31ebeac55f032fa3607b114fb27f76c5201b61d1559b41f6cac33d6777045a57cff6b06007c0b18eca4d26ff7cfd96dc20d"
            },
            {
                "key_image": "ae2bdfa423b8c83006cd49f60301da3d4e78a325adfb158d559e51b24c202c7a",
                "signature": "22ce2914a8cd7c4cc5cc5fe0b7157edfdc7d5f59aa74334480949198dc521b01506004d25f3721ac06fbdc22ad7340a23c42c16fc93691ba04f384094d15b805"
            },...]
  	}
}
</code></pre>
</div>

<h2 id="import_key_images"> import_key_images </h2>

<p>Import signed key images list and verify their spent status.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>signed_key_images</em> - array of signed key images:
    <ul>
      <li><em>key_image</em> - string;</li>
      <li><em>signature</em> - string;</li>
    </ul>
  </li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>height</em> - unsigned int;</li>
  <li><em>spent</em> - unsigned int; Amount (in atomic units) spent from those key images.</li>
  <li><em>unspent</em> - unsigned int; Amount (in atomic units) still available from those key images.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"import_key_images", "params":{"signed_key_images": [
            {
                "key_image": "db5ca195f5ae0aebb1a21a0744763e922a10f677a6e07ac587d1df8809195de8",
                "signature": "0c3c14e23e893f3f98d8c8f95605a31ebeac55f032fa3607b114fb27f76c5201b61d1559b41f6cac33d6777045a57cff6b06007c0b18eca4d26ff7cfd96dc20d"
            },
            {
                "key_image": "ae2bdfa423b8c83006cd49f60301da3d4e78a325adfb158d559e51b24c202c7a",
                "signature": "22ce2914a8cd7c4cc5cc5fe0b7157edfdc7d5f59aa74334480949198dc521b01506004d25f3721ac06fbdc22ad7340a23c42c16fc93691ba04f384094d15b805"
            }]}}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "height": 21238,
        "spent": 60890091854137259,
        "unspent": 2071092872342573
    }
}
</code></pre>
</div>

<h2 id="make_uri"> make_uri </h2>


<p>Create a payment URI using the official URI spec.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>address</em> - string; Wallet address</li>
  <li><em>amount</em> - unsigned int; (optional) the integer amount to receive, in <strong>atomic</strong> units</li>
  <li><em>token_amount</em> - unsigned int; (optional) the integer token amount to receive, in <strong>atomic</strong> units</li>
  <li><em>payment_id</em> - string; (optional) 16 or 64 character hexadecimal payment id</li>
  <li><em>recipient_name</em> - string; (optional) name of the payment recipient</li>
  <li><em>tx_description</em> - string; (optional) Description of the reason for the tx</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>uri</em> - string; This contains all the payment input information as a properly formatted payment URI</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"make_uri","params":{"address":"Safex5ztEZcNUScmGWJYEsPHaBPXbenyXaigRJrvrnEX6CUQjuEkgcgBomBp3cseeNLurzSzdzcThDdC7xFjPFuU2PjNFLfJH6J1E","token_amount":10,"payment_id":"420fa29b2d9a49f5","tx_description":"Testing out the make_uri function.","recipient_name":"safex testnet wallet"}}'  -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "uri": "safex:Safex5ztEZcNUScmGWJYEsPHaBPXbenyXaigRJrvrnEX6CUQjuEkgcgBomBp3cseeNLurzSzdzcThDdC7xFjPFuU2PjNFLfJH6J1E?tx_payment_id=420fa29b2d9a49f5&tx_token_amount=0.0000000010&recipient_name=safex%20testnet%20wallet&tx_description=Testing%20out%20the%20make_uri%20function."
    }
}
</code></pre>
</div>


<h2 id="parse_uri"> parse_uri </h2>


<p>Parse a payment URI to get payment information.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>uri</em> - string; This contains all the payment input information as a properly formatted payment URI</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>uri</em> - JSON object containing payment information:
    <ul>
      <li><em>address</em> - string; Wallet address</li>
      <li><em>amount</em> - unsigned int; Decimal amount to receive, in <strong>coin</strong> units (0 if not provided)</li>
      <li><em>token_amount</em> - unsigned int; Token amount to receive, in <strong>coin</strong> units (0 if not provided)</li>
      <li><em>payment_id</em> - string; 16 or 64 character hexadecimal payment id (empty if not provided)</li>
      <li><em>recipient_name</em> - string; Name of the payment recipient (empty if not provided)</li>
      <li><em>tx_description</em> - string; Description of the reason for the tx (empty if not provided)</li>
    </ul>
  </li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"parse_uri","params":{"uri":"safex:Safex5ztEZcNUScmGWJYEsPHaBPXbenyXaigRJrvrnEX6CUQjuEkgcgBomBp3cseeNLurzSzdzcThDdC7xFjPFuU2PjNFLfJH6J1E?tx_payment_id=420fa29b2d9a49f5&tx_token_amount=0.0000000010&recipient_name=safex%20testnet%20wallet&tx_description=Testing%20out%20the%20make_uri%20function."}}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "uri": {
            "address": "Safex5ztEZcNUScmGWJYEsPHaBPXbenyXaigRJrvrnEX6CUQjuEkgcgBomBp3cseeNLurzSzdzcThDdC7xFjPFuU2PjNFLfJH6J1E",
            "amount": 0,
            "payment_id": "420fa29b2d9a49f5",
            "recipient_name": "safex testnet wallet",
            "token_amount": 10,
            "tx_description": "Testing out the make_uri function."
        }
    }
}
</code></pre>
</div>

<h2 id="get_address_book"> get_address_book </h2>

<p>Retrieves entries from the address book.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>entries</em> - array of unsigned int; indices of the requested address book entries</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>entries</em> - array of entries:
    <ul>
      <li><em>address</em> - string; Public address of the entry</li>
      <li><em>description</em> - string; Description of this address entry</li>
      <li><em>index</em> - unsigned int;</li>
      <li><em>payment_id</em> - string;</li>
    </ul>
  </li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_address_book","params":{"entries":[0]}}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "entries": [
            {
                "address": "SafextzUTFwxzj4MGL6Ah496ihRo7AUuJfgdBewqeK5D6PC6LrJF5DbdJJ9nc39eSS3GD7Tk7sL5gYnHX6MJDrMJJYPRxePoCU62P",
                "description": "Third account",
                "index": 0,
                "payment_id": "0000000000000000000000000000000000000000000000000000000000000000"
            }
        ]
    }
}
</code></pre>
</div>

<h2 id="add_address_book"> add_address_book </h2>

<p>Add an entry to the address book.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>address</em> - string;</li>
  <li><em>payment_id</em> - (optional) string, defaults to "0000000000000000000000000000000000000000000000000000000000000000";</li>
  <li><em>description</em> - (optional) string, defaults to "";</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>index</em> - unsigned int; The index of the address book entry.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"add_address_book","params":{"address":"SafextzUTFwxzj4MGL6Ah496ihRo7AUuJfgdBewqeK5D6PC6LrJF5DbdJJ9nc39eSS3GD7Tk7sL5gYnHX6MJDrMJJYPRxePoCU62P","description":"Third account"}}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "index": 0
  }
}
</code></pre>
</div>

<h2 id="delete_address_book"> delete_address_book </h2>

<p>Delete an entry from the address book.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>index</em> - unsigned int; The index of the address book entry.</li>
</ul>

<p>Outputs: <em>None</em>.</p>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"delete_address_book","params":{"index":0}}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
  }
}
</code></pre>
</div>

<h2 id="rescan_spent"> rescan_spent </h2>

<p>Rescan the blockchain for spent outputs.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs: <em>None</em>.</p>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"rescan_spent"}' -H 'Content-Type: application/json'

{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
  }
}
</code></pre>
</div>

<h2 id="start_mining"> start_mining </h2>

<p>Start mining in the Safex daemon.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>threads_count</em> - unsigned int; Number of threads created for mining.</li>
  <li><em>do_background_mining</em> - boolean; Allow to start the miner in smart mining mode.</li>
  <li><em>ignore_battery</em> - boolean; Ignore battery status (for smart mining only)</li>
</ul>

<p>Outputs: <em>None</em>.</p>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"start_mining","params":{"threads_count":1,"do_background_mining":true,"ignore_battery":false}}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
  }
}
</code></pre>
</div>

<h2 id="stop_mining"> stop_mining </h2>

<p>Stop mining in the Safex daemon.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs: <em>None</em>.</p>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"stop_mining"}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
  }
}
</code></pre>
</div>

<h2 id="get_languages"> get_languages </h2>

<p>Get a list of available languages for your wallet's seed.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs:</p>

<ul>
  <li><em>languages</em> - array of string; List of available languages</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_languages"}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "languages": ["Deutsch","English","Español","Français","Italiano","Nederlands","Português","русский язык","日本語","简体中文 (中国)","Esperanto","Lojban"]
  }
}
</code></pre>
</div>

<h2 id="create_wallet"> create_wallet </h2>

<p>Create a new wallet. You need to have set the argument "–wallet-dir" when launching safex-wallet-rpc to make this work.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>filename</em> - string; Wallet file name.</li>
  <li><em>password</em> - string; (Optional) password to protect the wallet.</li>
  <li><em>language</em> - string; Language for your wallets' seed.</li>
</ul>

<p>Outputs: <em>None</em>.</p>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"create_wallet","params":{"filename":"mytestwallet","password":"mytestpassword","language":"English"}}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
  }
}
</code></pre>
</div>

<h2 id="open_wallet"> open_wallet </h2>

<p>Open a wallet. You need to have set the argument "–wallet-dir" when launching safex-wallet-rpc to make this work.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>filename</em> - string; wallet name stored in –wallet-dir.</li>
  <li><em>password</em> - string; (Optional) only needed if the wallet has a password defined.</li>
</ul>

<p>Outputs: <em>None</em>.</p>

<p>Example:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"open_wallet","params":{"filename":"mytestwallet","password":"mytestpassword"}}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
  }
}
</code></pre>
</div>

<h2 id="is_multisig"> is_multisig </h2>

<p>Check if a wallet is a multisig one.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs:</p>

<ul>
  <li><em>multisig</em> - boolean; States if the wallet is multisig</li>
  <li><em>ready</em> - boolean;</li>
  <li><em>threshold</em> - unsigned int; Amount of signature needed to sign a transfer.</li>
  <li><em>total</em> - unsigned int; Total amount of signature in the multisig wallet.</li>
</ul>

<p>Example for a non-multisig wallet:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"is_multisig"}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "multisig": false,
    "ready": false,
    "threshold": 0,
    "total": 0
  }
}
</code></pre>
</div>
<p>Example for a multisig wallet:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>$ curl -X POST http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"is_multisig"}' -H 'Content-Type: application/json'                  {
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "multisig": true,
    "ready": true,
    "threshold": 2,
    "total": 2
  }
}
</code></pre>
</div>

<h2 id="get_available_interest"> get_available_interest </h2>

<p>Gets total available interest, and available interest per staked tokens output.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs:</p>
<ul>
  <li><em>available_interest</em> - unsigned int;</li>
    <li><em>interest_per_output</em> - array of per_output:
    <ul>
      <li><em>amount</em> - unsigned int;</li>
      <li><em>interest</em> - unsigned int;</li>
      <li><em>block_height</em> - unsigned int;</li>
    </ul>
  </li>
</ul>
