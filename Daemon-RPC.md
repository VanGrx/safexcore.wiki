# Safex Daemon RPC Documentation
This is a list of the safex daemon(safexd) RPC calls, their inputs and outputs, and examples of each. There are 3 types of RPC calls used: JSON, Protobuf and custom interface.


Note: Safex blockchain has two currency allowed within. Safex Cash (Safex) and Safex Token (SFT). Safex Cash is divisible up to 10 decimal places. Every value is rendered in atomic units. Atomic unit refer to smallest fraction of 1 Safex coin.

NOTE2: Safex Tokens are not divisible but value is still expressed in atomic  units.

Index of JSON RPC Methods:
* <a href="#get_block_count"> get_block_count </a>
* <a href="#get_block_count"> getblockcount </a>
* <a href="#on_get_block_hash"> on_get_block_hash </a>
* <a href="#on_get_block_hash"> on_getblockhash </a>
* <a href="#get_block_template"> get_block_template </a>
* <a href="#get_block_template"> getblocktemplate </a>
* <a href="#submit_block"> submit_block </a>
* <a href="#submit_block"> submitblock </a>
* <a href="#get_last_block_header"> get_last_block_header </a>
* <a href="#get_last_block_header"> getlastblockheader </a>
* <a href="#get_block_header_by_hash"> get_block_header_by_hash </a>
* <a href="#get_block_header_by_hash"> getblockheaderbyhash </a>
* <a href="#get_block_header_by_height"> get_block_header_by_height </a>
* <a href="#get_block_header_by_height"> getblockheaderbyheight </a>
* <a href="#get_block_headers_range"> get_block_headers_range </a>
* <a href="#get_block_headers_range"> getblockheadersrange </a>
* <a href="#get_block"> get_block </a>
* <a href="#get_block"> getblock </a>
* <a href="#get_connections"> get_connections </a>
* <a href="#get_info"> get_info </a>
* <a href="#hard_fork_info"> hard_fork_info </a>
* <a href="#set_bans"> set_bans </a>
* <a href="#get_bans"> get_bans </a>
* <a href="#flush_txpool"> flush_txpool </a>
* <a href="#get_output_histogram"> get_output_histogram </a>
* <a href="#get_version"> get_version </a>
* <a href="#get_coinbase_tx_sum"> get_coinbase_tx_sum </a>
* <a href="#get_fee_estimate"> get_fee_estimate </a>
* <a href="#get_alternate_chains"> get_alternate_chains </a>
* <a href="#relay_tx"> relay_tx </a>
* <a href="#sync_info"> sync_info </a>
* <a href="#get_txpool_backlog"> get_txpool_backlog </a>
* <a href="#get_output_distribution"> get_output_distribution </a>
* <a href="#decode_safex_output"> decode_safex_output </a>

Protobuf RPC methods:

* <a href="#proto/get_transactions"> proto/get_transactions </a>
* <a href="#proto/get_blocks"> proto/get_blocks </a>
* <a href="#proto/get_output_histogram"> proto/get_output_histogram </a>
* <a href="#proto/get_outputs"> proto/get_outputs </a>
* <a href="#proto/sendrawtransaction"> proto/sendrawtransaction </a>

Other RPC methods:

* <a href="#get_height"> get_height </a>
* <a href="#get_height"> getheight </a>
* <a href="#get_blocksbin"> get_blocks.bin </a>
* <a href="#get_blocksbin"> getblocks.bin </a>
* <a href="#get_blocks_by_heightbin"> get_blocks_by_height.bin </a>
* <a href="#get_blocks_by_heightbin"> getblocks_by_height.bin </a>
* <a href="#get_hashesbin"> get_hashes.bin </a>
* <a href="#get_hashesbin"> gethashes.bin </a>
* <a href="#get_o_indexesbin"> get_o_indexes.bin </a>
* <a href="#get_random_outsbin"> get_random_outs.bin </a>
* <a href="#get_random_outsbin"> getrandom_outs.bin </a>
* <a href="#get_outsbin"> get_outs.bin </a>
* <a href="#get_transactions"> get_transactions </a>
* <a href="#get_transactions"> gettransactions </a>
* <a href="#get_alt_blocks_hashes"> get_alt_blocks_hashes </a>
* <a href="#is_key_image_spent"> is_key_image_spent </a>
* <a href="#send_raw_transaction"> send_raw_transaction </a>
* <a href="#send_raw_transaction"> sendrawtransaction </a>
* <a href="#start_mining"> start_mining </a>
* <a href="#stop_mining"> stop_mining </a>
* <a href="#mining_status"> mining_status </a>
* <a href="#save_bc"> save_bc </a>
* <a href="#get_peer_list"> get_peer_list </a>
* <a href="#set_log_hash_rate"> set_log_hash_rate </a>
* <a href="#set_log_level"> set_log_level </a>
* <a href="#set_log_categories"> set_log_categories </a>
* <a href="#get_transaction_pool"> get_transaction_pool </a>
* <a href="#get_transaction_pool_hashes.bin"> get_transaction_pool_hashes.bin </a>
* <a href="#get_transaction_pool_stats"> get_transaction_pool_stats </a>
* <a href="#stop_daemon"> stop_daemon </a>
* <a href="#get_info"> get_info </a>
* <a href="#get_info"> getinfo </a>
* <a href="#get_staked_tokens"> get_staked_tokens </a>
* <a href="#get_interest_map"> get_interest_map </a>
* <a href="#get_network_fee"> get_network_fee </a>
* <a href="#get_safex_account_info"> get_safex_account_info </a>
* <a href="#get_safex_accounts"> get_safex_accounts </a>
* <a href="#get_safex_offers"> get_safex_offers </a>
* <a href="#get_safex_ratings"> get_safex_ratings </a>
* <a href="#get_safex_price_pegs"> get_safex_price_pegs </a>
* <a href="#get_limit"> get_limit </a>
* <a href="#set_limit"> set_limit </a>
* <a href="#out_peers"> out_peers </a>
* <a href="#in_peers"> in_peers </a>
* <a href="#start_save_graph"> start_save_graph </a>
* <a href="#stop_save_graph"> stop_save_graph </a>
* <a href="#get_outs"> get_outs </a>
* <a href="#update"> update </a>

<hr />
<h3 id="get_block_count"><strong>get_block_count</strong></h3>

<p>Look up how many blocks are in the longest chain known to the node.</p>

<p>Alias: <em>getblockcount</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs:</p>

<ul>
  <li><em>count</em> - unsigned int; Number of blocks in longest chain seen by the node.</li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_block_count"}' -H 'Content-Type: application/json'  

{  
  "id": "0",  
  "jsonrpc": "2.0",  
  "result": {  
    "count": 993163,  
    "status": "OK"  
  }  
}  
</code></pre></div></div>
<hr />
<h3 id="on_get_block_hash"><strong>on_get_block_hash</strong></h3>

<p>Look up a block's hash by its height.</p>

<p>Alias: <em>on_getblockhash</em>.</p>

<p>Inputs:</p>

<ul>
  <li>block height (int array of length 1)</li>
</ul>

<p>Outputs:</p>

<ul>
  <li>block hash (string)</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"on_get_block_hash","params":[1000]}' -H 'Content-Type: application/json'

{
  "id": "0",
  "jsonrpc": "2.0",
  "result": "83ae6093f372081aa353b134b8274b321fd22bc6053ab6f7ce491419490f80c6"
}
</code></pre></div></div>
<hr />
<h3 id="get_block_template"><strong>get_block_template</strong></h3>

<p>Get a block template on which mining a new block.</p>

<p>Alias: <em>getblocktemplate</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>wallet_address</em> - string; Address of wallet to receive coinbase transactions if block is successfully mined.</li>
  <li><em>reserve_size</em> - unsigned int; Reserve size.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>blocktemplate_blob</em> - string; Blob on which to try to mine a new block.</li>
  <li><em>blockhashing_blob</em> - string; Blob on which to try to find a valid nonce.</li>
  <li><em>difficulty</em> - unsigned int; Difficulty of next block.</li>
  <li><em>expected_reward</em> - unsigned int; Coinbase reward expected to be received if block is successfully mined.</li>
  <li><em>height</em> - unsigned int; Height on which to mine.</li>
  <li><em>prev_hash</em> - string; Hash of the most recent block on which to mine the next block.</li>
  <li><em>reserved_offset</em> - unsigned int; Reserved offset.</li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>

  <li><em>seed_hash</em> - string; RandomX seed hash </li>
  <li><em>next_seed_hash</em> - string; RandomX next seed hash </li>

</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_block_template","params":{"wallet_address":"44GBHzv6ZyQdJkjqZje6KLZ3xSyN1hBSFAnLP6EAqJtCRVzMzZmeXTC2AHKDS9aEDTRKmo6a6o9r9j86pYfhCWDkKjbtcns","reserve_size":60}' -H 'Content-Type: application/json'

{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "blockhashing_blob": "070786a498d705f8dc58791266179087907a2ff4cd883615216749b97d2f12173171c725a6f84a00000000fc751ea4a94c2f840751eaa36138eee66dda15ef554e7d6594395827994e31da10",
    "blocktemplate_blob": "070786a498d705f8dc58791266179087907a2ff4cd883615216749b97d2f12173171c725a6f84a0000000002aeab5f01fff2aa5f01e0a9d0f2f08a01028fdb3d5b5a2c363d36ea17a4add99a23a3ec7935b4c3e1e0364fcc4295c7a2ef5f01f912b15f5d17c1539d4722f79d8856d8654c5af87f54cfb3a4ff7f6b512b2a08023c000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000f1755090c809421d69873c161e7969b8bf33cee3b451dd4859bfc244a705f0b4900498f804b6023e13fa023a0fb759e8b7c9a39506a21442bc47077beeedc6b78d34c4ebdae91bd96097ccc9a882bc5056568b0d2f1f06559368fea4acba8e745444e883e53156d5083c1fd260edf05292934c8b40c098b81fe4e261720bdd272b209e317247a1d2c55dc4718891af0d16273c5a610f36f382a3bf50f54808aaa6a508e51d4601dd0d8fbf8b3b1685066ce121666a1409e8ac7a4d673c1cc36d10b825f764af647441f53230518e4d2efbcf8791c6060912c76e90db4982a66d51bbd96290bbb34db8080b216c2940cec407260bf5e2c3a5ee280835f15298f0801e9d98c4d414792282fbc2c28c3e20bc0fcb1829b5c3ad8f8d20847be8fdb2a949fd96f0205fbd6d271c880c5d8c83e9813606cd803a44d377fdeae45bfa67112132af601e9b3b0613ba7dff2ec3d4b935c447b47bfe39f7b950981b2f4c66c0d853e2218f1f69229a9b608c3d98be09b6d4d640a9f6ff0e920dbacf7e58b59554c0b398b1ae4b1d497104b4e4e745d850eed7eddb8aa93437427bf442ae5beb22cbf10a8fa738ea38cfa5d86dfd30675d4be11a38016e36936fd5601e52643e8b8bc433702ea7ae6149309c95b898cc854850e73fe0b95c5b8879b7325ecd4",
    "difficulty": 61043624293,
    "expected_reward": 4771949057248,
    "height": 1561970,
    "prev_hash": "f8dc58791266179087907a2ff4cd883615216749b97d2f12173171c725a6f84a",
    "reserved_offset": 129,
    "status": "OK",
    "untrusted": false
  }
}
</code></pre></div></div>
<hr />
<h3 id="submit_block"><strong>submit_block</strong></h3>

<p>Submit a mined block to the network.</p>

<p>Alias: <em>submitblock</em>.</p>

<p>Inputs:</p>

<ul>
  <li>Block blob data - array of strings; list of block blobs which have been mined.  See <a href="#get_block_template">get_block_template</a> to get a blob on which to mine.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>status</em> - string; Block submit status.</li>
</ul>

<p>In this example, a block blob which has not been mined is submitted:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"submit_block","params":["0707e6bdfedc053771512f1bc27c62731ae9e8f2443db64ce742f4e57f5cf8d393de28551e441a0000000002fb830a01ffbf830a018cfe88bee283060274c0aae2ef5730e680308d9c00b6da59187ad0352efe3c71d36eeeb28782f29f2501bd56b952c3ddc3e350c2631d3a5086cac172c56893831228b17de296ff4669de020200000000"]' -H 'Content-Type: application/json'

{
  "id": "0",
  "jsonrpc": "2.0",
  "error": {
    "code": -7,
    "message": "Block not accepted"
  }
}
</code></pre></div></div>
<hr />
<h3 id="get_last_block_header"><strong>get_last_block_header</strong></h3>

<p>Block header information for the most recent block is easily retrieved with this method. No inputs are needed.</p>

<p>Alias: <em>getlastblockheader</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs:</p>

<ul>
  <li><em>block_header</em> - A structure containing block header information.
    <ul>
      <li><em>block_size</em> - unsigned int; The block size in bytes.</li>
      <li><em>depth</em> -  unsigned int; The number of blocks succeeding this block on the blockchain. A larger number means an older block.</li>
      <li><em>difficulty</em> - unsigned int; The strength of the Safex network based on mining power.</li>
      <li><em>hash</em> - string; The hash of this block.</li>
      <li><em>height</em> - unsigned int; The number of blocks preceding this block on the blockchain.</li>
      <li><em>major_version</em> - unsigned int; The major version of the Safex protocol at this block height.</li>
      <li><em>minor_version</em> - unsigned int; The minor version of the Safex protocol at this block height.</li>
      <li><em>nonce</em> - unsigned int; a cryptographic random one-time number used in mining a block.</li>
      <li><em>num_txes</em> - unsigned int; Number of transactions in the block, not counting the coinbase tx.</li>
      <li><em>orphan_status</em> - boolean; Usually <code class="highlighter-rouge">false</code>. If <code class="highlighter-rouge">true</code>, this block is not part of the longest chain.</li>
      <li><em>prev_hash</em> - string; The hash of the block immediately preceding this block in the chain.</li>
      <li><em>reward</em> - unsigned int; The amount of new atomic unitsgenerated in this block and rewarded to the miner. </li>
      <li><em>timestamp</em> - unsigned int; The unix time at which the block was recorded into the blockchain.</li>
    </ul>
  </li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
</ul>

<p>In this example, the most recent block (1562023 at the time) is returned:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_last_block_header"}' -H 'Content-Type: application/json'

{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "block_header": {
      "block_size": 103,
      "depth": 0,
      "difficulty": 2777559569,
      "hash": "4e50d76a0765acf6ab6e0fcbc41fd21be4ff0d32793f56829619ea6e917ba3fc",
      "height": 660361,
      "major_version": 7,
      "minor_version": 7,
      "nonce": 1906564,
      "num_txes": 0,
      "orphan_status": false,
      "prev_hash": "c3033e59450505a21e5ea14baf2e433f459eae1f7d679661b93e8b996f579f61",
      "reward": 2000000000000,
      "timestamp": 1615998304
    },
    "status": "OK",
    "untrusted": false
  }
}
</code></pre></div></div>
<hr />
<h3 id="get_block_header_by_hash"><strong>get_block_header_by_hash</strong></h3>

<p>Block header information can be retrieved using either a block's hash or height. This method includes a block's hash as an input parameter to retrieve basic information about the block.</p>

<p>Alias: <em>getblockheaderbyhash</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>hash</em> - string; The block's sha256 hash.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>block_header</em> - A structure containing block header information. See <a href="#get_last_block_header">get_last_block_header</a>.</li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
</ul>

<p>In this example, block 660361 is looked up by its hash:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_block_header_by_hash","params":{"hash":"4e50d76a0765acf6ab6e0fcbc41fd21be4ff0d32793f56829619ea6e917ba3fc"}}' -H 'Content-Type: application/json'


{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "block_header": {
      "block_size": 103,
      "depth": 2,
      "difficulty": 2777559569,
      "hash": "4e50d76a0765acf6ab6e0fcbc41fd21be4ff0d32793f56829619ea6e917ba3fc",
      "height": 660361,
      "major_version": 7,
      "minor_version": 7,
      "nonce": 1906564,
      "num_txes": 0,
      "orphan_status": false,
      "prev_hash": "c3033e59450505a21e5ea14baf2e433f459eae1f7d679661b93e8b996f579f61",
      "reward": 2000000000000,
      "timestamp": 1615998304
    },
    "status": "OK",
    "untrusted": false
  }
}
</code></pre></div></div>
<hr />
<h3 id="get_block_header_by_height"><strong>get_block_header_by_height</strong></h3>

<p>Similar to <a href="#get_block_header_by_hash">get_block_header_by_hash</a> above, this method includes a block's height as an input parameter to retrieve basic information about the block.</p>

<p>Alias: <em>getblockheaderbyheight</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>height</em> - unsigned int; The block's height.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>block_header</em> - A structure containing block header information. See <a href="#get_last_block_header">get_last_block_header</a>.</li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
</ul>

<p>In this example, block 660300 is looked up by its height (notice that the returned information is the same as in the previous example):</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_block_header_by_height","params":{"height":660300}}' -H 'Content-Type: application/json'

{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "block_header": {
      "block_size": 103,
      "depth": 65,
      "difficulty": 2395400053,
      "hash": "28d8a53b705aef33ac7297e8b0d54afb8dc5e373a02f5ab44502fafd119e1d5d",
      "height": 660300,
      "major_version": 7,
      "minor_version": 7,
      "nonce": 723982,
      "num_txes": 0,
      "orphan_status": false,
      "prev_hash": "da58f2286e54d5815d92a0b891a04368636b8f72076aec3bd39e0da8bb9b1b00",
      "reward": 2000000000000,
      "timestamp": 1615990985
    },
    "status": "OK",
    "untrusted": false
  }
}
</code></pre></div></div>
<hr />
<h3 id="get_block_headers_range"><strong>get_block_headers_range</strong></h3>

<p>Similar to <a href="#get_block_header_by_height">get_block_header_by_height</a> above, but for a range of blocks. This method includes a starting block height and an ending block height as parameters to retrieve basic information about the range of blocks.</p>

<p>Alias: <em>getblockheadersrange</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>start_height</em> - unsigned int; The starting block's height.</li>
  <li><em>end_height</em> - unsigned int; The ending block's height.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>headers</em> - array of <code class="highlighter-rouge">block_header</code> (a structure containing block header information. See <a href="#get_last_block_header">get_last_block_header</a>).</li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
</ul>

<p>In this example, blocks range from height 1545999 to 1546000 is looked up (notice that the returned informations are ascending order and that it is at the April 2018 network upgrade time):</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_block_headers_range","params":{"start_height":133122,"end_height":133123}}' -H 'Content-Type: application/json'


{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "headers": [{
      "block_size": 99,
      "depth": 527247,
      "difficulty": 623375389,
      "hash": "27f70ce34214daa428252ddbc150841c0db75370f8b618ee280099d03b90875f",
      "height": 133122,
      "major_version": 3,
      "minor_version": 3,
      "nonce": 2164323472,
      "num_txes": 0,
      "orphan_status": false,
      "prev_hash": "d7311d24204ce60be4789cb913a0b545d0c8d8e96afab711c7e684977ee059bb",
      "reward": 600000000000,
      "timestamp": 1551629096
    },{
      "block_size": 99,
      "depth": 527246,
      "difficulty": 643579611,
      "hash": "8fcf7ad136e55a828f5a24b7e614fa705c11abe99f97e8d8edcdbb882f1ad5a1",
      "height": 133123,
      "major_version": 3,
      "minor_version": 3,
      "nonce": 3120566849,
      "num_txes": 0,
      "orphan_status": false,
      "prev_hash": "27f70ce34214daa428252ddbc150841c0db75370f8b618ee280099d03b90875f",
      "reward": 600000000000,
      "timestamp": 1551629134
    }],
    "status": "OK",
    "untrusted": false
  }
}
</code></pre></div></div>
<hr />
<h3 id="get_block"><strong>get_block</strong></h3>

<p>Full block information can be retrieved by either block height or hash, like with the above block header calls. For full block information, both lookups use the same method, but with different input parameters.</p>

<p>Alias: <em>getblock</em>.</p>

<p>Inputs (pick one of the following):</p>

<ul>
  <li><em>height</em> - unsigned int; The block's height.</li>
  <li><em>hash</em> - string; The block's hash.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>blob</em> - string; Hexadecimal blob of block information.</li>
  <li><em>block_header</em> - A structure containing block header information. See <a href="#get_last_block_header">get_last_block_header</a>.</li>
  <li><em>json</em> - json string; JSON formatted block details:
    <ul>
      <li><em>major_version</em> - Same as in block header.</li>
      <li><em>minor_version</em> - Same as in block header.</li>
      <li><em>timestamp</em> - Same as in block header.</li>
      <li><em>prev_id</em> - Same as <code class="highlighter-rouge">prev_hash</code> in block header.</li>
      <li><em>nonce</em> - Same as in block header.</li>
      <li><em>miner_tx</em> - Miner transaction information
        <ul>
          <li><em>version</em> - Transaction version number.</li>
          <li><em>unlock_time</em> - The block height when the coinbase transaction becomes spendable.</li>
          <li><em>vin</em> - List of transaction inputs:
            <ul>
              <li><em>gen</em> - Miner txs are coinbase txs, or "gen".
                <ul>
                  <li><em>height</em> - This block height, a.k.a. when the coinbase is generated.</li>
                </ul>
              </li>
            </ul>
          </li>
          <li><em>vout</em> - List of transaction outputs. Each output contains:
            <ul>
              <li><em>amount</em> - The amount of the output, in atomic units.</li>
              <li><em>target</em> - txout_target_v
                <ul>
                  <li><em>key</em> - crypto::public_key </li>
                </ul>
              </li>
            </ul>
          </li>
          <li><em>extra</em> - Usually called the "transaction ID" but can be used to include any random 32 byte/64 character hex string.</li>
          <li><em>signatures</em> - Contain signatures of tx signers. Coinbased txs do not have signatures.</li>
        </ul>
      </li>
      <li><em>tx_hashes</em> - List of hashes of non-coinbase transactions in the block. If there are no other transactions, this will be an empty list.</li>
    </ul>
  </li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
</ul>

<p><strong>Look up by height:</strong></p>

<p>In the following example, block 213213 is looked up by its height. Note that block 213213 does not have any non-coinbase transactions. (See the next example for a block with extra transactions):</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_block","params":{"height":213213}}' -H 'Content-Type: application/json'

{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "blob": "0303f2d8bbe80531d29a97c49fd50d18a4ace79f37bce0a5893b7845dadd5487abfc2c31fb254b2c6400450199820d01ffdd810d0180e0a596bb110002813a733f22a18a4e1824eba8e60830da608ef1b223dbe99c6f4363e04593d0cd3001eb3eebb2a61b4b04eadcc569282bf6642cf67d797ea17713c5b0030ecdd069e5020d3930303100070000002590c0a400",
    "block_header": {
      "block_size": 99,
      "depth": 447156,
      "difficulty": 427087817,
      "hash": "b1620d5ecb4ac98a0351405356ed96f56e9df199b5287df90a800046882f6da2",
      "height": 213213,
      "major_version": 3,
      "minor_version": 3,
      "nonce": 1157653548,
      "num_txes": 0,
      "orphan_status": false,
      "prev_hash": "31d29a97c49fd50d18a4ace79f37bce0a5893b7845dadd5487abfc2c31fb254b",
      "reward": 600000000000,
      "timestamp": 1561259122
    },
    "json": "{\n  \"major_version\": 3, \n  \"minor_version\": 3, \n  \"timestamp\": 1561259122, \n  \"prev_id\": \"31d29a97c49fd50d18a4ace79f37bce0a5893b7845dadd5487abfc2c31fb254b\", \n  \"nonce\": 1157653548, \n  \"miner_tx\": {\n    \"version\": 1, \n    \"unlock_time\": 213273, \n    \"vin\": [ {\n        \"gen\": {\n          \"height\": 213213\n        }\n      }\n    ], \n    \"vout\": [ {\n        \"amount\": 600000000000, \n        \"token_amount\": 0, \n        \"target\": {\n          \"key\": \"813a733f22a18a4e1824eba8e60830da608ef1b223dbe99c6f4363e04593d0cd\"\n        }\n      }\n    ], \n    \"extra\": [ 1, 235, 62, 235, 178, 166, 27, 75, 4, 234, 220, 197, 105, 40, 43, 246, 100, 44, 246, 125, 121, 126, 161, 119, 19, 197, 176, 3, 14, 205, 208, 105, 229, 2, 13, 57, 48, 48, 49, 0, 7, 0, 0, 0, 37, 144, 192, 164\n    ], \n    \"signatures\": [ ]\n  }, \n  \"tx_hashes\": [ ]\n}",
    "miner_tx_hash": "eb38e10c80a8581dcb4c5925a14dd24dcdc9f9300dd0acd10f7bd69dd07af3e9",
    "status": "OK",
    "untrusted": false
  }
}
</code></pre></div></div>

<p><strong>Look up by hash:</strong></p>

<p>In the following example, block 213213 is looked up by its hash:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_block","params":{"hash":"b1620d5ecb4ac98a0351405356ed96f56e9df199b5287df90a800046882f6da2"}}' -H 'Content-Type: application/json'

{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "blob": "0303f2d8bbe80531d29a97c49fd50d18a4ace79f37bce0a5893b7845dadd5487abfc2c31fb254b2c6400450199820d01ffdd810d0180e0a596bb110002813a733f22a18a4e1824eba8e60830da608ef1b223dbe99c6f4363e04593d0cd3001eb3eebb2a61b4b04eadcc569282bf6642cf67d797ea17713c5b0030ecdd069e5020d3930303100070000002590c0a400",
    "block_header": {
      "block_size": 99,
      "depth": 447156,
      "difficulty": 427087817,
      "hash": "b1620d5ecb4ac98a0351405356ed96f56e9df199b5287df90a800046882f6da2",
      "height": 213213,
      "major_version": 3,
      "minor_version": 3,
      "nonce": 1157653548,
      "num_txes": 0,
      "orphan_status": false,
      "prev_hash": "31d29a97c49fd50d18a4ace79f37bce0a5893b7845dadd5487abfc2c31fb254b",
      "reward": 600000000000,
      "timestamp": 1561259122
    },
    "json": "{\n  \"major_version\": 3, \n  \"minor_version\": 3, \n  \"timestamp\": 1561259122, \n  \"prev_id\": \"31d29a97c49fd50d18a4ace79f37bce0a5893b7845dadd5487abfc2c31fb254b\", \n  \"nonce\": 1157653548, \n  \"miner_tx\": {\n    \"version\": 1, \n    \"unlock_time\": 213273, \n    \"vin\": [ {\n        \"gen\": {\n          \"height\": 213213\n        }\n      }\n    ], \n    \"vout\": [ {\n        \"amount\": 600000000000, \n        \"token_amount\": 0, \n        \"target\": {\n          \"key\": \"813a733f22a18a4e1824eba8e60830da608ef1b223dbe99c6f4363e04593d0cd\"\n        }\n      }\n    ], \n    \"extra\": [ 1, 235, 62, 235, 178, 166, 27, 75, 4, 234, 220, 197, 105, 40, 43, 246, 100, 44, 246, 125, 121, 126, 161, 119, 19, 197, 176, 3, 14, 205, 208, 105, 229, 2, 13, 57, 48, 48, 49, 0, 7, 0, 0, 0, 37, 144, 192, 164\n    ], \n    \"signatures\": [ ]\n  }, \n  \"tx_hashes\": [ ]\n}",
    "miner_tx_hash": "eb38e10c80a8581dcb4c5925a14dd24dcdc9f9300dd0acd10f7bd69dd07af3e9",
    "status": "OK",
    "untrusted": false
  }
}
</code></pre></div></div>
<hr />
<h3 id="get_connections"><strong>get_connections</strong></h3>

<p>Retrieve information about incoming and outgoing connections to your node.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs:</p>

<ul>
  <li><em>connections</em> - List of all connections and their info:
    <ul>
      <li><em>address</em> - string; The peer's address, actually IPv4 &amp; port</li>
      <li><em>avg_download</em> - unsigned int; Average bytes of data downloaded by node.</li>
      <li><em>avg_upload</em> - unsigned int; Average bytes of data uploaded by node.</li>
      <li><em>connection_id</em> - string; The connection ID</li>
      <li><em>current_download</em> - unsigned int; Current bytes downloaded by node.</li>
      <li><em>current_upload</em> - unsigned int; Current bytes uploaded by node.</li>
      <li><em>height</em>- unsigned int; The peer height</li>
      <li><em>host</em> - string; The peer host</li>
      <li><em>incoming</em> - boolean; Is the node getting information from your node?</li>
      <li><em>ip</em> - string; The node's IP address.</li>
      <li><em>live_time</em> - unsigned int</li>
      <li><em>local_ip</em> - boolean</li>
      <li><em>localhost</em> - boolean</li>
      <li><em>peer_id</em> - string; The node's ID on the network.</li>
      <li><em>port</em> - string; The port that the node is using to connect to the network.</li>
      <li><em>recv_count</em> - unsigned int</li>
      <li><em>recv_idle_time</em> - unsigned int</li>
      <li><em>send_count</em> - unsigned int</li>
      <li><em>send_idle_time</em> - unsigned int</li>
      <li><em>state</em> - string</li>
      <li><em>support_flags</em> - unsigned int</li>
    </ul>
  </li>
</ul>

<p>Following is an example of <code class="highlighter-rouge">get_connections</code> and it's return:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_connections"}' -H 'Content-Type: application/json'

{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "connections": [{
      "address": "78.113.187.55:34850",
      "avg_download": 0,
      "avg_upload": 0,
      "connection_id": "123218949fa033dbbb5733cccd851802",
      "current_download": 0,
      "current_upload": 0,
      "height": 660370,
      "host": "78.113.187.55",
      "incoming": true,
      "ip": "78.113.187.55",
      "live_time": 802,
      "local_ip": false,
      "localhost": false,
      "peer_id": "8ce16c15b1750a88",
      "port": "34850",
      "recv_count": 72426,
      "recv_idle_time": 9,
      "send_count": 48170,
      "send_idle_time": 10,
      "state": "state_normal",
      "support_flags": 1
    }],
    "status": "OK"
  }
}
</code></pre></div></div>
<hr />
<h3 id="get_info"><strong>get_info</strong></h3>

<p>Retrieve general information about the state of your node and the network.</p>

<p>Alias:</p>

<ul>
  <li><em>/get_info</em></li>
  <li><em>/getinfo</em></li>
</ul>

<p>See other RPC Methods <a href="#get_info-not-json">/get_info (not JSON)</a></p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs:</p>

<ul>
  <li><em>alt_blocks_count</em> - unsigned int; Number of alternative blocks to main chain.</li>
  <li><em>block_size_limit</em> - unsigned int; Maximum allowed block size</li>
  <li><em>block_size_median</em> - unsigned int; Median block size of latest 100 blocks</li>
  <li><em>bootstrap_daemon_address</em> - string; <a class="info-tooltip" data-tooltip="A node to which a daemon connects to give immediate usability to wallets while syncing" href="/resources/moneropedia/bootstrap-node.html">Bootstrap node</a> to give immediate usability to wallets while syncing by proxying RPC to it. (Note: the replies may be untrustworthy).</li>
  <li><em>cumulative_difficulty</em> - unsigned int; Cumulative difficulty of all blocks in the blockchain.</li>
  <li><em>difficulty</em> - unsigned int; Network difficulty (analogous to the strength of the network)</li>
  <li><em>free_space</em> - unsigned int; Available disk space on the node.</li>
  <li><em>grey_peerlist_size</em> - unsigned int; Grey Peerlist Size</li>
  <li><em>height</em> - unsigned int; Current length of longest chain known to daemon.</li>
  <li><em>height_without_bootstrap</em> - unsigned int; Current length of the local chain of the daemon.</li>
  <li><em>incoming_connections_count</em> - unsigned int; Number of peers connected to and pulling from your node.</li>
  <li><em>mainnet</em> - boolean; States if the node is on the mainnet (<code class="highlighter-rouge">true</code>) or not (<code class="highlighter-rouge">false</code>).</li>
  <li><em>offline</em> - boolean; States if the node is offline (<code class="highlighter-rouge">true</code>) or online (<code class="highlighter-rouge">false</code>).</li>
  <li><em>outgoing_connections_count</em> - unsigned int; Number of peers that you are connected to and getting information from.</li>
  <li><em>rpc_connections_count</em> - unsigned int; Number of RPC client connected to the daemon (Including this RPC request).</li>
  <li><em>stagenet</em> - boolean; States if the node is on the stagenet (<code class="highlighter-rouge">true</code>) or not (<code class="highlighter-rouge">false</code>).</li>
  <li><em>start_time</em> - unsigned int; Start time of the daemon, as UNIX time.</li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>target</em> - unsigned int; Current target for next proof of work.</li>
  <li><em>target_height</em> - unsigned int; The height of the next block in the chain.</li>
  <li><em>testnet</em> - boolean; States if the node is on the testnet (<code class="highlighter-rouge">true</code>) or not (<code class="highlighter-rouge">false</code>).</li>
  <li><em>top_block_hash</em> - string; Hash of the highest block in the chain.</li>
  <li><em>tx_count</em> - unsigned int; Total number of non-coinbase transaction in the chain.</li>
  <li><em>tx_pool_size</em> - unsigned int; Number of transactions that have been broadcast but not included in a block.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
  <li><em>was_bootstrap_ever_used</em> - boolean; States if a bootstrap node has ever been used since the daemon started.</li>
  <li><em>white_peerlist_size</em> - unsigned int; White Peerlist Size</li>
</ul>

<p>Following is an example <code class="highlighter-rouge">get_info</code> call and its return:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_info"}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "alt_blocks_count": 0,
    "block_size_limit": 120000,
    "block_size_median": 103,
    "bootstrap_daemon_address": "",
    "cumulative_difficulty": 982944443793350,
    "difficulty": 2779626728,
    "free_space": 507204501504,
    "grey_peerlist_size": 414,
    "height": 660371,
    "height_without_bootstrap": 660371,
    "incoming_connections_count": 4,
    "issued_coins": 868422182176519064,
    "issued_tokens": 1885974016,
    "mainnet": true,
    "migrated_tokens": 1641289609,
    "offline": false,
    "outgoing_connections_count": 8,
    "rpc_connections_count": 2,
    "stagenet": false,
    "start_time": 1615997493,
    "status": "OK",
    "target": 120,
    "target_height": 660360,
    "testnet": false,
    "top_block_hash": "25927a3ec729858a41afbfb7caf5ce82ea3b7ad68cd32b67a9187cb39b2712c4",
    "tx_count": 551978,
    "tx_pool_size": 5,
    "untrusted": false,
    "was_bootstrap_ever_used": false,
    "white_peerlist_size": 33
  }
}
</code></pre></div></div>
<hr />
<h3 id="hard_fork_info"><strong>hard_fork_info</strong></h3>

<p>Look up information regarding hard fork voting and readiness.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs:</p>

<ul>
  <li><em>earliest_height</em> - unsigned int; Block height at which hard fork would be enabled if voted in.</li>
  <li><em>enabled</em> - boolean; Tells if hard fork is enforced.</li>
  <li><em>state</em> - unsigned int; Current hard fork state: 0 (There is likely a hard fork), 1 (An update is needed to fork properly), or 2 (Everything looks good).</li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>threshold</em> - unsigned int; Minimum percent of votes to trigger hard fork. Default is 80.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
  <li><em>version</em> - unsigned int; The major block version for the fork.</li>
  <li><em>votes</em> - unsigned int; Number of votes towards hard fork.</li>
  <li><em>voting</em> - unsigned int; Hard fork voting status.</li>
  <li><em>window</em> - unsigned int; Number of blocks over which current votes are cast. Default is 10080 blocks.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"hard_fork_info"}' -H 'Content-Type: application/json'
{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "earliest_height": 605700,
    "enabled": true,
    "state": 2,
    "status": "OK",
    "threshold": 0,
    "untrusted": false,
    "version": 7,
    "votes": 10080,
    "voting": 7,
    "window": 10080
  }
}
</code></pre></div></div>
<hr />
<h3 id="set_bans"><strong>set_bans</strong></h3>

<p>Ban another node by IP.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>bans</em> - A list of nodes to ban:
    <ul>
      <li><em>host</em> - string; Host to ban (IP in A.B.C.D form - will support I2P address in the future).</li>
      <li><em>ip</em> - unsigned int; IP address to ban, in Int format.</li>
      <li><em>ban</em> - boolean; Set <code class="highlighter-rouge">true</code> to ban.</li>
      <li><em>seconds</em> - unsigned int; Number of seconds to ban node.</li>
    </ul>
  </li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
</ul>

<p>Examples:</p>

<p><strong>banning by host</strong></p>

<p>In the following example, host is banned with its IP address string-formatted as A.B.C.D:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"set_bans","params":{"bans":[{"host":"55.113.22.35","ban":true,"seconds":30}]}}' -H  'Content-Type: application/json'

{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "status": "OK"
  }
}
</code></pre></div></div>

<p><strong>banning by ip</strong></p>

<p>In the following example, integer-formatted IP is banned:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"set_bans","params":{"bans":[{"ip":588673335,"ban":true,"seconds":30}]}}' -H  'Content-Type: application/json' 

{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "status": "OK"
  }
}
</code></pre></div></div>
<hr />
<h3 id="get_bans"><strong>get_bans</strong></h3>

<p>Get list of banned IPs.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs:</p>

<ul>
  <li><em>bans</em> - List of banned nodes:
    <ul>
      <li><em>host</em> - string; Banned host (IP in A.B.C.D form).</li>
      <li><em>ip</em> - unsigned int; Banned IP address, in Int format.</li>
      <li><em>seconds</em> - unsigned int; Local Unix time that IP is banned until.</li>
    </ul>
  </li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_bans"}' -H 'Content-Type: application/json'

{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "bans": [{
      "host": "55.113.22.35",
      "ip": 588673335,
      "seconds": 28
    }],
    "status": "OK"
  }
}
</code></pre></div></div>
<hr />
<h3 id="flush_txpool"><strong>flush_txpool</strong></h3>

<p>Flush tx ids from transaction pool</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>txids</em> - array of strings; Optional, list of transactions IDs to flush from pool (all tx ids flushed if empty).</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
</ul>

<p>Example:</p>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"flush_txpool","params":{"txids":["f7e2f96cacec029df5f365c6be11c8f9dcd728f5b138ba8e43ff5bf223f23c7e"]}}' -H 'Content-Type: application/json'

{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "status": "OK"
  }
}
</code></pre></div></div>
<hr />
<h3 id="get_output_histogram"><strong>get_output_histogram</strong></h3>

<p>Get a histogram of output amounts. For all amounts (possibly filtered by parameters), gives the number of outputs on the chain for that amount.
RingCT outputs counts as 0 amount.</p>

<p>Inputs:</p>

<ul>
  <li><em>amounts</em> - list of unsigned int</li>
  <li><em>min_count</em> - unsigned int</li>
  <li><em>max_count</em> - unsigned int</li>
  <li><em>unlocked</em> - boolean</li>
  <li><em>recent_cutoff</em> - unsigned int</li>
  <li><em>out_type</em> - tx_out_type (used when sending via binaries) </li>
  <li><em>out_type_as_int</em> - unsigned int (used when sending from from generic command. If this field is present, out_type is overriden) </li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>histogram</em> - list of histogram entries, in the following structure:
    <ul>
      <li><em>amount</em> - unsigned int; Output amount in atomic units. </li>
      <li><em>total_instances</em> - unsigned int;</li>
      <li><em>unlocked_instances</em> - unsigned int;</li>
      <li><em>recent_instances</em> - unsigned int;</li>
    </ul>
  </li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_output_histogram","params":{"amounts":[20000000000], "out_type_as_int":0}}' -H 'Content-Type: application/json'

{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "histogram": [{
      "amount": 20000000000,
      "recent_instances": 0,
      "total_instances": 381458,
      "unlocked_instances": 0
    }],
    "status": "OK",
    "untrusted": false
  }
}
</code></pre></div></div>
<hr />
<h3 id="get_coinbase_tx_sum"><strong>get_coinbase_tx_sum</strong></h3>

<p>Get the coinbase amount and the fees amount for n last blocks starting at particular height</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>height</em> - unsigned int; Block height from which getting the amounts</li>
  <li><em>count</em> - unsigned int; number of blocks to include in the sum</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>emission_amount</em> - unsigned int; amount of coinbase reward in atomic units. </li>
  <li><em>fee_amount</em> - unsigned int; amount of fees in atomic units. </li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_coinbase_tx_sum","params":{"height":200000,"count":200}}' -H 'Content-Type: application/json'

{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "emission_amount": 120000000000000,
    "fee_amount": 23840000000,
    "status": "OK"
  }
}
</code></pre></div></div>
<hr />
<h3 id="get_version"><strong>get_version</strong></h3>

<p>Give the node current version</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs:</p>

<ul>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
  <li><em>version</em> - unsigned int;</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_version"}' -H 'Content-Type: application/json'

{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "status": "OK",
    "untrusted": false,
    "version": 65555
  }
}
</code></pre></div></div>
<hr />
<h3 id="get_fee_estimate"><strong>get_fee_estimate</strong></h3>

<p>Gives an estimation on fees per byte.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>grace_blocks</em> - unsigned int; Optional</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>fee</em> - unsigned int; Amount of fees estimated per byte in atomic units. </li>
  <li><em>quantization_mask</em> - unsigned int; Final fee should be rounded up to an even multiple of this value</li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_fee_estimate"}' -H 'Content-Type: application/json'

{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "fee": 333340000,
    "status": "OK",
    "untrusted": false
  }
}
</code></pre></div></div>
<hr />
<h3 id="get_alternate_chains"><strong>get_alternate_chains</strong></h3>

<p>Display alternative chains seen by the node.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs:</p>

<ul>
  <li><em>chains</em> - array of chains, the following structure:
    <ul>
      <li><em>block_hash</em> - string; the block hash of the first diverging block of this alternative chain.</li>
      <li><em>difficulty</em> - unsigned int; the cumulative difficulty of all blocks in the alternative chain.</li>
      <li><em>height</em> - unsigned int; the block height of the first diverging block of this alternative chain.</li>
      <li><em>length</em> - unsigned int; the length in blocks of this alternative chain, after divergence.</li>
    </ul>
  </li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_alternate_chains"}' -H 'Content-Type: application/json'

{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "chains": [{
      "block_hash": "95e4ffcfc39497cee585d8b935568302ac6f428172c229edf972885f82fa2efb",
      "difficulty": 6383156800115,
      "height": 157359,
      "length": 2
    }],
    "status": "OK"
  }
}
</code></pre></div></div>
<hr />
<h3 id="relay_tx"><strong>relay_tx</strong></h3>

<p>Relay a list of transaction IDs.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>txids</em> - array of string; list of transaction IDs to relay</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"relay_tx","params":{"txids":["83e30998256d7d28760074954d6883efb19e2443a97d723dd41ea633298e470c"]}}' -H 'Content-Type: application/json'

{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "status": "OK"
  }
}
</code></pre></div></div>
<hr />
<h3 id="sync_info"><strong>sync_info</strong></h3>

<p>Get synchronisation informations</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs:</p>

<ul>
  <li><em>height</em> - unsigned int;</li>
  <li><em>peers</em> - array of peer structure, defined as follows:
    <ul>
      <li><em>info</em> - structure of connection info, as defined in <a href="#get_connections">get_connections</a></li>
    </ul>
  </li>
  <li><em>spans</em> - array of span structure, defined as follows (optional, absent if node is fully synced):
    <ul>
      <li><em>connection_id</em> - string; Id of connection</li>
      <li><em>nblocks</em> - unsigned int; number of blocks in that span</li>
      <li><em>rate</em> - unsigned int; connection rate</li>
      <li><em>remote_address</em> - string; peer address the node is downloading (or has downloaded) than span from</li>
      <li><em>size</em> - unsigned int; total number of bytes in that span's blocks (including txes)</li>
      <li><em>speed</em> - unsigned int; connection speed</li>
      <li><em>start_block_height</em> - unsigned int; block height of the first block in that span</li>
    </ul>
  </li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>target_height</em> - unsigned int; target height the node is syncing from (will be 0 if node is fully synced)</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"sync_info"}' -H 'Content-Type: application/json'

{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "height": 1563543,
    "peers": [{
      "info": {
        "address": "51.43.11.128:17401",
        "avg_download": 0,
        "avg_upload": 5,
        "connection_id": "9773a76819002aad137ceb5f0f463356",
        "current_download": 2,
        "current_upload": 0,
        "height": 661094,
        "host": "51.43.11.128",
        "incoming": false,
        "ip": "51.43.11.128",
        "live_time": 475,
        "local_ip": false,
        "localhost": false,
        "peer_id": "32bedc24031a3183",
        "port": "17401",
        "recv_count": 953247,
        "recv_idle_time": 11,
        "send_count": 179119,
        "send_idle_time": 11,
        "state": "state_normal",
        "support_flags": 1
      }
    }],
    "status": "OK",
    "target_height": 661068
  }
}
</code></pre></div></div>
<hr />
<h3 id="get_txpool_backlog"><strong>get_txpool_backlog</strong></h3>

<p>Get all transaction pool backlog</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs:</p>

<ul>
  <li><em>backlog</em>: array of structures <em>tx_backlog_entry</em> (in binary form):
    <ul>
      <li><em>blob_size</em> - unsigned int (in binary form)</li>
      <li><em>fee</em> - unsigned int (in binary form)</li>
      <li><em>time_in_pool</em> - unsigned int (in binary form)</li>
    </ul>
  </li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_txpool_backlog"}' -H 'Content-Type: application/json'

{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "backlog": "...Binary...",
    "status": "OK",
    "untrusted": false
  }
}
</code></pre></div></div><hr />
<h3 id="get_output_distribution"><strong>get_output_distribution</strong></h3>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>amounts</em> - array of unsigned int; amounts to look for</li>
  <li><em>cumulative</em> - boolean; (optional, default is <code class="highlighter-rouge">false</code>) States if the result should be cumulative (<code class="highlighter-rouge">true</code>) or not (<code class="highlighter-rouge">false</code>)</li>
  <li><em>from_height</em> - unsigned int; (optional, default is 0) starting height to check from</li>
  <li><em>to_height</em> - unsigned int; (optional, default is 0) ending height to check up to</li>
  <li><em>out_type</em> - tx_out_type (used when sending via binaries) </li>
  <li><em>out_type_as_int</em> - unsigned int (used when sending from from generic command. If this field is present, out_typem is overriden) </li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>distributions</em> - array of structure distribution as follows:
    <ul>
      <li><em>amount</em> - unsigned int</li>
      <li><em>base</em> - unsigned int</li>
      <li><em>distribution</em> - array of unsigned int</li>
      <li><em>start_height</em> - unsigned int</li>
    </ul>
  </li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_output_distribution","params":{"amounts":[628780000],"from_height":1462078}}' -H 'Content-Type: application/json'

{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "distributions": [{
      "amount": 2628780000,
      "base": 0,
      "distribution": "",
      "start_height": 1462078
    }],
    "status": "OK"
  }
}
</code></pre></div></div>
<hr />
<h3 id="decode_safex_output"><strong>decode_safex_output</strong></h3>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>data</em> - array of unsigned int; Binary data of the output</li>
  <li><em>output_type</em> - unsigned int; </li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>parsed_fields</em> - array structured as follows:
    <ul>
      <li><em>field</em> - string</li>
      <li><em>value</em> - string</li>
    </ul>
  </li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/json_rpc -d '{"jsonrpc":"2.0","id":"0", "method": "decode_safex_output", "params": {"data": [ 5, 97, 112, 112, 108, 101, 153, 214, 189, 84, 28, 13, 178, 17, 241, 159, 76, 199, 211, 218, 50, 35, 68, 124, 117, 142, 197, 173, 239, 20, 101, 32, 50, 251, 38, 140, 103, 121, 16, 102, 111, 114, 32, 115, 97, 108, 101, 32, 98, 121, 32, 107, 105, 110, 103], "output_type": 15}}' -H 'Content-Type: application/json'

{
  "id": "0",
  "jsonrpc": "2.0",
  "result": {
    "parsed_fields": [{
      "field": "username",
      "value": "apple"
    },{
      "field": "account_data",
      "value": "for sale by king"
    },{
      "field": "pkey",
      "value": "99d6bd541c0db211f19f4cc7d3da3223447c758ec5adef14652032fb268c6779"
    }],
    "status": "OK"
  }
}`
</code></pre></div></div>


<hr />

<h2 id="other-daemon-rpc-calls">Protobuf RPC Calls</h2>


<p>Protobuf RPC calls are designed to allow basic interaction with a daemon needed to implement Safex wallet in almost any language without too much additional work. </p>


<hr />
<h3 id="proto/get_transactions"><strong>proto/get_transactions</strong></h3>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>txs_hashes</em> - string list; List of transaction hashes to look up.</li>
  <li><em>prune</em> - boolean; Optional (<code class="highlighter-rouge">false</code> by default).</li>
</ul>

<p>Outputs:</p>

<ul>
  
  <li><em>protobuf_content</em> - txs in protobuf format </li>
  <li><em>missed_tx</em> - array of strings. (Optional - returned if not empty) Transaction hashes that could not be found.</li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
</ul>
<hr />
<h3 id="proto/get_blocks"><strong>proto/get_blocks</strong></h3>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>start_height</em> - unsigned int</li>
  <li><em>end_height</em> - unsigned int</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>protobuf_content</em> - blocks in protobuf format </li>
</ul>




<hr />
<h3 id="proto/get_output_histogram"><strong>proto/get_output_histogram</strong></h3>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>amounts</em> - list of unsigned int</li>
  <li><em>min_count</em> - unsigned int</li>
  <li><em>max_count</em> - unsigned int</li>
  <li><em>unlocked</em> - boolean</li>
  <li><em>recent_cutoff</em> - unsigned int</li>
  <li><em>out_type</em> - unsigned int </li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>protobuf_content</em> - output histogram in protobuf format </li>
</ul>



<hr />
<h3 id="proto/get_outputs"><strong>proto/get_outputs</strong></h3>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>outputs</em> array of <em>get_outputs_out</em> structure as follows:
    <ul>
      <li><em>amount</em> - unsigned int;</li>
      <li><em>index</em> - unsigned int;</li>
    </ul>
  </li>
  <li><em>out_type</em> - unsigned int </li>

</ul>

<p>Outputs:</p>

<ul>
  
  <li><em>protobuf_content</em> - outputs in protobuf format </li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
</ul>



<hr />
<h3 id="proto/sendrawtransaction"><strong>proto/sendrawtransaction</strong></h3>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>proto_content</em> - Full transaction information in protobuf format</li>
  <li><em>do_not_relay</em> - boolean; Stop relaying transaction to other nodes (default is <code class="highlighter-rouge">false</code>).</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>txid</em> - string; Transaction ID.</li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good. Any other value means that something went wrong.</li>
  <li><em>reason</em> - string; Additional information. Currently empty or "Not relayed" if transaction was accepted but not relayed.</li>
  <li><em>not_relayed</em> - boolean; Transaction was not relayed (<code class="highlighter-rouge">true</code>) or relayed (<code class="highlighter-rouge">false</code>).</li>
  <li><em>low_mixin</em> - boolean; Mixin count is too low (<code class="highlighter-rouge">true</code>) or OK (<code class="highlighter-rouge">false</code>).</li>
  <li><em>double_spend</em> - boolean;  Transaction is a double spend (<code class="highlighter-rouge">true</code>) or not (<code class="highlighter-rouge">false</code>).</li>
  <li><em>invalid_input</em> - boolean; Input is invalid (<code class="highlighter-rouge">true</code>) or valid (<code class="highlighter-rouge">false</code>).</li>
  <li><em>invalid_output</em> - boolean; Output is invalid (<code class="highlighter-rouge">true</code>) or valid (<code class="highlighter-rouge">false</code>).</li>
  <li><em>too_big</em> - boolean; Transaction size is too big (<code class="highlighter-rouge">true</code>) or OK (<code class="highlighter-rouge">false</code>).</li>
  <li><em>overspend</em> - boolean; Transaction uses more money than available (<code class="highlighter-rouge">true</code>) or not (<code class="highlighter-rouge">false</code>).</li>
  <li><em>fee_too_low</em> - boolean; Fee is too low (<code class="highlighter-rouge">true</code>) or OK (<code class="highlighter-rouge">false</code>).</li>
  <li><em>not_rct</em> - boolean; Transaction is a standard ring transaction (<code class="highlighter-rouge">true</code>) or a ring confidential transaction (<code class="highlighter-rouge">false</code>).</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
</ul>

<h2 id="other-daemon-rpc-calls">Other Daemon RPC Calls</h2>

<p>Not all daemon RPC calls use the JSON_RPC interface. This section gives examples of these calls.</p>

<p>The data structure for these calls is different than the JSON RPC calls. Whereas the JSON RPC methods were called using the <code class="highlighter-rouge">/json_rpc</code> extension and specifying a method, these methods are called at their own extensions. For example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>IP=127.0.0.1
PORT=18081
METHOD='gettransactions'
PARAMS='{"txs_hashes":["d6e48158472848e6687173a91ae6eebfa3e1d778e65252ee99d7515d63090408"]}'
curl \
  http://$IP:$PORT/$METHOD \
  -d $PARAMS \
  -H 'Content-Type: application/json'
</code></pre></div></div>

<p>Note: It is recommended to use JSON RPC where such alternatives exist, rather than the following methods. For example, the recommended way to get a node's height is via the JSON RPC methods <a href="#getinfo">get_info</a> or <a href="#get_last_block_header">get_last_block_header</a>, rather than <a href="#getheight">getheight</a> below.</p>

<p>For calls that end with <strong>.bin</strong>, the data is exchanged in the form of binary, serialized objects, as defined in the <a href="https://github.com/safex/safexcore/blob/master/src/rpc/core_rpc_server_commands_defs.h">Core RPC Server</a>.</p>
<hr />
<h3 id="get_height"><strong>/get_height</strong></h3>

<p>Get the node's current height.</p>

<p>Alias: <em>/getheight</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs:</p>

<ul>
  <li><em>height</em> - unsigned int; Current length of longest chain known to daemon.</li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
</ul>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/get_height -H 'Content-Type: application/json'

{
  "height": 661107,
  "status": "OK",
  "untrusted": false
}
</code></pre></div></div>
<hr />
<h3 id="get_blocksbin"><strong>/get_blocks.bin</strong></h3>

<p>Get all blocks info. Binary request.</p>

<p>Alias: <em>/getblocks.bin</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>block_ids</em> - binary array of hashes; first 10 blocks id goes sequential, next goes in pow(2,n) offset, like 2, 4, 8, 16, 32, 64 and so on, and the last one is always genesis block</li>
  <li><em>start_height</em> - unsigned int</li>
  <li><em>prune</em> - boolean</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>blocks</em> - array of block complete entries</li>
  <li><em>current_height</em> - unsigned int</li>
  <li><em>output_indices</em> - structure as follows:
    <ul>
      <li><em>indices</em> - array of tx output indices, structure as follows:
        <ul>
          <li><em>indices</em> - array of unsigned int</li>
        </ul>
      </li>
    </ul>
  </li>
  <li><em>start_height</em> - unsigned int</li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
</ul>
<hr />
<h3 id="get_blocks_by_heightbin"><strong>/get_blocks_by_height.bin</strong></h3>

<p>Get blocks by height. Binary request.</p>

<p>Alias: <em>/getblocks_by_height.bin</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>heights</em> - array of unsigned int; list of block heights</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>blocks</em> - array of block complete entries</li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
</ul>
<hr />
<h3 id="get_hashesbin"><strong>/get_hashes.bin</strong></h3>

<p>Get hashes. Binary request.</p>

<p>Alias: <em>/gethashes.bin</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>block_ids</em> - binary array of hashes; first 10 blocks id goes sequential, next goes in pow(2,n) offset, like 2, 4, 8, 16, 32, 64 and so on, and the last one is always genesis block</li>
  <li><em>start_height</em> - unsigned int</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>current_height</em> - unsigned int</li>
  <li><em>m_block_ids</em> - binary array of hashes; see <em>block_ids</em> above.</li>
  <li><em>start_height</em> - unsigned int</li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
</ul>
<hr />
<h3 id="get_o_indexesbin"><strong>/get_o_indexes.bin</strong></h3>

<p>Get global outputs of transactions. Binary request.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>txid</em> - binary txid</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>o_indexes</em> - array of unsigned int; List of output indexes</li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
</ul>
<hr />
<h3 id="get_random_outsbin"><strong>/get_random_outs.bin</strong></h3>

<p>Get outputs. Binary request.</p>

<p>Alias: <em>getrandom_outs.bin</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>amounts</em> - array of unsigned int </li>
  <li><em>out_type</em> - tx_out_type </li>
  <li><em>outs_count</em> - unsigned int; Number of outs needed. </li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>outs</em> - array of structure <em>outs_for_amount</em> as follows:
    <ul>
      <li><em>amount</em> - unsigned int;</li>
      <li><em>output_type</em> - tx_out_type </li>
      <li><em>outs</em> - array of structure <em>out_entry</em> as follows:
        <ul>
         <li><em>global_amount_index</em> - unsigned int;</li>
         <li><em>out_key</em> - crypto::public_key </li>
        </ul>
    </ul>
  </li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
</ul>
<hr />
<h3 id="get_outsbin"><strong>/get_outs.bin</strong></h3>

<p>Get outputs. Binary request.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>outputs</em> - array of structure <em>get_outputs_out</em> as follows:
    <ul>
      <li><em>amount</em> - unsigned int;</li>
      <li><em>index</em> - unsigned int;</li>
    </ul>
  </li>
  <li><em>out_type</em> - tx_out_type </li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>outs</em> - array of structure <em>outkey</em> as follows:
    <ul>
      <li><em>amount</em> - unsigned int;</li>
      <li><em>height</em> - unsigned int; block height of the output</li>
      <li><em>key</em> - the public key of the output</li>
      <li><em>mask</em></li>
      <li><em>txid</em> - transaction id</li>
      <li><em>unlocked</em> - boolean; States if output is locked (<code class="highlighter-rouge">false</code>) or not (<code class="highlighter-rouge">true</code>)</li>
    </ul>
  </li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
</ul>
<hr />
<h3 id="get_transactions"><strong>/get_transactions</strong></h3>

<p>Look up one or more transactions by hash.</p>

<p>Alias: <em>/gettransactions</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>txs_hashes</em> - string list; List of transaction hashes to look up.</li>
  <li><em>decode_as_json</em> - boolean; Optional (<code class="highlighter-rouge">false</code> by default). If set <code class="highlighter-rouge">true</code>, the returned transaction information will be decoded rather than binary.</li>
  <li><em>prune</em> - boolean; Optional (<code class="highlighter-rouge">false</code> by default).</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>missed_tx</em> - array of strings. (Optional - returned if not empty) Transaction hashes that could not be found.</li>
  <li><em>status</em> - General RPC error code. "OK" means everything looks good.</li>
  <li><em>txs</em> - array of structure <em>entry</em> as follows:
    <ul>
      <li><em>as_hex</em> - string; Full transaction information as a hex string.</li>
      <li><em>as_json</em> - json string; List of transaction info:
        <ul>
          <li><em>version</em> - Transaction version</li>
          <li><em>unlock_time</em> - If not 0, this tells when a transaction output is spendable.</li>
          <li><em>vin</em> - List of inputs into transaction:
            <ul>
              <li><em>key</em> - The public key of the previous output spent in this transaction.
                <ul>
                  <li><em>amount</em> - The amount of the input, in atomic units.</li>
                  <li><em>key_offsets</em> - A list of integer offets to the input.</li>
                  <li><em>k_image</em> - The key image for the given input</li>
                </ul>
              </li>
            </ul>
          </li>
          <li><em>vout</em> - List of outputs from transaction:
            <ul>
              <li><em>amount</em> - Amount of transaction output, in atomic units.</li>
              <li><em>target</em> - Output destination information:
                <ul>
                  <li><em>key</em> - The stealth public key of the receiver. Whoever owns the private key associated with this key controls this transaction output.</li>
                </ul>
              </li>
            </ul>
          </li>
          <li><em>extra</em> - Usually called the "payment ID" but can be used to include any random 32 bytes.</li>
          <li><em>signatures</em> - List of signatures used in ring signature to hide the true origin of the transaction.</li>
        </ul>
      </li>
      <li><em>block_height</em> - unsigned int; block height including the transaction</li>
      <li><em>block_timestamp</em> - unsigned int; Unix time at chich the block has been added to the blockchain</li>
      <li><em>double_spend_seen</em> - boolean; States if the transaction is a double-spend (<code class="highlighter-rouge">true</code>) or not (<code class="highlighter-rouge">false</code>)</li>
      <li><em>in_pool</em> - boolean; States if the transaction is in pool (<code class="highlighter-rouge">true</code>) or included in a block (<code class="highlighter-rouge">false</code>)</li>
      <li><em>output_indices</em> - array of unsigned int; transaction indexes</li>
      <li><em>tx_hash</em> - string; transaction hash</li>
    </ul>
  </li>
  <li><em>txs_as_hex</em> - string; Full transaction information as a hex string (old compatibility parameter)</li>
  <li><em>txs_as_json</em> - json string; (Optional - returned if set in inputs. Old compatibility parameter) List of transaction as in <em>as_json</em> above:</li>
</ul>

<p>Example 1: Return transaction information in binary format.</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/get_transactions -d '{"txs_hashes":["d6e48158472848e6687173a91ae6eebfa3e1d778e65252ee99d7515d63090408"]}' -H 'Content-Type: application/json'

{
  "status": "OK",
  "txs": [{
    "as_hex": "...",
    "as_json": "",
    "block_height": 993442,
    "block_timestamp": 1457749396,
    "double_spend_seen": false,
    "in_pool": false,
    "output_indices": [198769,418598,176616,50345,509],
    "tx_hash": "d6e48158472848e6687173a91ae6eebfa3e1d778e65252ee99d7515d63090408"
  }],
  "txs_as_hex": ["..."],
  "untrusted": false
}
</code></pre></div></div>

<p>Example 2: Decode returned transaction information in JSON format. Note: the "vin", "vout" and "signatures" list have been truncated in the displayed return for space considerations.</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/get_transactions -d '{"txs_hashes":["d6e48158472848e6687173a91ae6eebfa3e1d778e65252ee99d7515d63090408"],"decode_as_json":true}' -H 'Content-Type: application/json'

{
  "status": "OK",
  "txs": [{
    "as_hex": "...",
    "as_json": "{\n  \"version\": 1, \n  \"unlock_time\": 0, \n  \"vin\": [ {\n      \"key\": {\n        \"amount\": 9999999999, \n        \"key_offsets\": [ 691\n        ], \n        \"k_image\": \"6ebee1b651a8da723462b4891d471b990ddc226049a0866d3029b8e2f75b7012\"\n      }\n    }, {\n      \"key\": {\n        \"amount\": 9000000000000, \n        \"key_offsets\": [ 175760\n        ], \n        \"k_image\": \"200bd02b70ee707441a8863c5279b4e4d9f376dc97a140b1e5bc7d72bc508069\"\n      }\n    }, ... \n  ], \n  \"vout\": [ {\n      \"amount\": 60000000000, \n      \"target\": {\n        \"key\": \"8c792dea94dab48160e067fb681edd6247ba375281fbcfedc03cb970f3b98e2d\"\n      }\n    }, {\n      \"amount\": 700000000000, \n      \"target\": {\n        \"key\": \"1ab33e69737e157d23e33274c42793be06a8711670e73fa10ecebc604f87cc71\"\n      }\n    }, ... \n  ], \n  \"extra\": [ 1, 3, 140, 109, 156, 205, 47, 148, 153, 9, 17, 93, 83, 33, 162, 110, 152, 1, 139, 70, 121, 19, 138, 10, 44, 6, 55, 140, 242, 124, 143, 219, 172\n  ], \n  \"signatures\": [ \"fd82214a59c99d9251fa00126d353f9cf502a80d8993a6c223e3c802a40ab405555637f495903d3ba558312881e586d452e6e95826d8e128345f6c0a8f9f350e\", \"8c04ef50cf34afa3a9ec19c457143496f8cf7045ed869b581f9efa2f1d65e30f1cec5272b00e9c61a34bdd3c78cf82ae8ef4df3132f70861391069b9c255cd08\", ... ]\n}",
    "block_height": 993442,
    "block_timestamp": 1457749396,
    "double_spend_seen": false,
    "in_pool": false,
    "output_indices": [198769,418598,176616,50345,509],
    "tx_hash": "d6e48158472848e6687173a91ae6eebfa3e1d778e65252ee99d7515d63090408"
  }],
  "txs_as_hex": ["..."],
  "txs_as_json": ["{\n  \"version\": 1, \n  \"unlock_time\": 0, \n  \"vin\": [ {\n      \"key\": {\n        \"amount\": 9999999999, \n        \"key_offsets\": [ 691\n        ], \n        \"k_image\": \"6ebee1b651a8da723462b4891d471b990ddc226049a0866d3029b8e2f75b7012\"\n      }\n    }, {\n      \"key\": {\n        \"amount\": 9000000000000, \n        \"key_offsets\": [ 175760\n        ], \n        \"k_image\": \"200bd02b70ee707441a8863c5279b4e4d9f376dc97a140b1e5bc7d72bc508069\"\n      }\n    }, ... \n  ], \n  \"vout\": [ {\n      \"amount\": 60000000000, \n      \"target\": {\n        \"key\": \"8c792dea94dab48160e067fb681edd6247ba375281fbcfedc03cb970f3b98e2d\"\n      }\n    }, {\n      \"amount\": 700000000000, \n      \"target\": {\n        \"key\": \"1ab33e69737e157d23e33274c42793be06a8711670e73fa10ecebc604f87cc71\"\n      }\n    }, ... \n  ], \n  \"extra\": [ 1, 3, 140, 109, 156, 205, 47, 148, 153, 9, 17, 93, 83, 33, 162, 110, 152, 1, 139, 70, 121, 19, 138, 10, 44, 6, 55, 140, 242, 124, 143, 219, 172\n  ], \n  \"signatures\": [ \"fd82214a59c99d9251fa00126d353f9cf502a80d8993a6c223e3c802a40ab405555637f495903d3ba558312881e586d452e6e95826d8e128345f6c0a8f9f350e\", \"8c04ef50cf34afa3a9ec19c457143496f8cf7045ed869b581f9efa2f1d65e30f1cec5272b00e9c61a34bdd3c78cf82ae8ef4df3132f70861391069b9c255cd08\", ... ]\n}"],
  "untrusted": false
}
</code></pre></div></div>

<p>Example 3: Returned a missed (unexisting) transaction.</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>curl http://127.0.0.1:17402/get_transactions -d '{"txs_hashes":["d6e48158472848e6687173a91ae6eebfa3e1d778e65252ee99d7515d63090409"]}' -H 'Content-Type: application/json'

{
  "missed_tx": ["d6e48158472848e6687173a91ae6eebfa3e1d778e65252ee99d7515d63090409"],
  "status": "OK",
  "untrusted": false
}
</code></pre></div></div>
<hr />
<h3 id="get_alt_blocks_hashes"><strong>/get_alt_blocks_hashes</strong></h3>

<p>Get the known blocks hashes which are not on the main chain.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em></p>

<p>Outputs:</p>

<ul>
  <li><em>blks_hashes</em> - array of strings; list of alternative blocks hashes to main chain</li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/get_alt_blocks_hashes -H 'Content-Type: application/json'

{
  "blks_hashes": ["9c2277c5470234be8b32382cdf8094a103aba4fcd5e875a6fc159dc2ec00e011","637c0e0f0558e284493f38a5fcca3615db59458d90d3a5eff0a18ff59b83f46f","6f3adc174a2e8082819ebb965c96a095e3e8b63929ad9be2d705ad9c086a6b1c","697cf03c89a9b118f7bdf11b1b3a6a028d7b3617d2d0ed91322c5709acf75625","d99b3cf3ac6f17157ac7526782a3c3b9537f89d07e069f9ce7821d74bd9cad0e","e97b62109a6303233dcd697fa8545c9fcbc0bf8ed2268fede57ddfc36d8c939c","70ff822066a53ad64b04885c89bbe5ce3e537cdc1f7fa0dc55317986f01d1788","b0d36b209bd0d4442b55ea2f66b5c633f522401f921f5a85ea6f113fd2988866"],
  "status": "OK",
  "untrusted": false
}
</code></pre></div></div>
<hr />
<h3 id="is_key_image_spent"><strong>/is_key_image_spent</strong></h3>

<p>Check if outputs have been spent using the key image associated with the output.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>key_images</em> - string list; List of key image hex strings to check.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>spent_status</em> - unsigned int list; List of statuses for each image checked. Statuses are follows: 0 = unspent, 1 = spent in blockchain, 2 = spent in transaction pool</li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/is_key_image_spent -d '{"key_images":["8d1bd8181bf7d857bdb281e0153d84cd55a3fcaa57c3e570f4a49f935850b5e3","7319134bfc50668251f5b899c66b005805ee255c136f0e1cecbb0f3a912e09d4"]}' -H 'Content-Type: application/json'

{
  "spent_status": [1,2],
  "status": "OK"
  "untrusted": false
}
</code></pre></div></div>
<hr />
<h3 id="send_raw_transaction"><strong>/send_raw_transaction</strong></h3>

<p>Broadcast a raw transaction to the network.</p>

<p>Alias: <em>/sendrawtransaction</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>tx_as_hex</em> - string; Full transaction information as hexidecimal string.</li>
  <li><em>do_not_relay</em> - boolean; Stop relaying transaction to other nodes (default is <code class="highlighter-rouge">false</code>).</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>double_spend</em> - boolean;  Transaction is a double spend (<code class="highlighter-rouge">true</code>) or not (<code class="highlighter-rouge">false</code>).</li>
  <li><em>fee_too_low</em> - boolean; Fee is too low (<code class="highlighter-rouge">true</code>) or OK (<code class="highlighter-rouge">false</code>).</li>
  <li><em>invalid_input</em> - boolean; Input is invalid (<code class="highlighter-rouge">true</code>) or valid (<code class="highlighter-rouge">false</code>).</li>
  <li><em>invalid_output</em> - boolean; Output is invalid (<code class="highlighter-rouge">true</code>) or valid (<code class="highlighter-rouge">false</code>).</li>
  <li><em>low_mixin</em> - boolean; Mixin count is too low (<code class="highlighter-rouge">true</code>) or OK (<code class="highlighter-rouge">false</code>).</li>
  <li><em>not_rct</em> - boolean; Transaction is a standard ring transaction (<code class="highlighter-rouge">true</code>) or a ring confidential transaction (<code class="highlighter-rouge">false</code>).</li>
  <li><em>not_relayed</em> - boolean; Transaction was not relayed (<code class="highlighter-rouge">true</code>) or relayed (<code class="highlighter-rouge">false</code>).</li>
  <li><em>overspend</em> - boolean; Transaction uses more money than available (<code class="highlighter-rouge">true</code>) or not (<code class="highlighter-rouge">false</code>).</li>
  <li><em>reason</em> - string; Additional information. </li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good. Any other value means that something went wrong.</li>
  <li><em>too_big</em> - boolean; Transaction size is too big (<code class="highlighter-rouge">true</code>) or OK (<code class="highlighter-rouge">false</code>).</li>
  <li><em>non_supported_version</em> - boolean; Transaction is not a supported version (<code class="highlighter-rouge">true</code>) or a version that is supported by the blockchain (<code class="highlighter-rouge">false</code>).</li>
  <li><em>safex_verification_failed</em> - boolean; Safex related verifications failed (<code class="highlighter-rouge">true</code>) or Safex related verifications passed (<code class="highlighter-rouge">false</code>).</li>
  <li><em>safex_invalid_command</em> - boolean; Safex command code is invalid (<code class="highlighter-rouge">true</code>) or valid (<code class="highlighter-rouge">false</code>).</li>
  <li><em>safex_invalid_command_params</em> - boolean; Safex command params are not valid and verifications for inputs failed (<code class="highlighter-rouge">true</code>) or valid (<code class="highlighter-rouge">false</code>).</li>
  <li><em>safex_command_execution_failed</em> - boolean; Safex command verification for inputs failed (<code class="highlighter-rouge">true</code>) or passed (<code class="highlighter-rouge">false</code>).</li>
  <li><em>safex_invalid_input</em> - boolean; Safex inputs are invalid and not verified with outputs (<code class="highlighter-rouge">true</code>) or inputs are valid (<code class="highlighter-rouge">false</code>).</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
</ul>

<p>Example (No return information included here.):</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/send_raw_transaction -d '{"tx_as_hex":"de6a3...", "do_not_relay":false}' -H 'Content-Type: application/json'
</code></pre></div></div>
<hr />
<h3 id="start_mining"><strong>/start_mining</strong></h3>

<p>Start mining on the daemon.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>do_background_mining</em> - boolean; States if the mining should run in background (<code class="highlighter-rouge">true</code>) or foreground (<code class="highlighter-rouge">false</code>).</li>
  <li><em>ignore_battery</em> - boolean; States if batery state (on laptop) should be ignored (<code class="highlighter-rouge">true</code>) or not (<code class="highlighter-rouge">false</code>).</li>
  <li><em>miner_address</em> - string; Account address to mine to.</li>
  <li><em>threads_count</em> - unsigned int; Number of mining thread to run.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good. Any other value means that something went wrong.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/start_mining -d '{"do_background_mining":false,"ignore_battery":true,"miner_address":"47xu3gQpF569au9C2ajo5SSMrWji6xnoE5vhr94EzFRaKAGw6hEGFXYAwVADKuRpzsjiU1PtmaVgcjUJF89ghGPhUXkndHc","threads_count":1}' -H 'Content-Type: application/json'

{
  "status": "OK"
}
</code></pre></div></div>
<hr />
<h3 id="stop_mining"><strong>/stop_mining</strong></h3>

<p>Stop mining on the daemon.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs:</p>

<ul>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good. Any other value means that something went wrong.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/stop_mining -H 'Content-Type: application/json'

{
  "status": "OK"
}
</code></pre></div></div>
<hr />
<h3 id="mining_status"><strong>/mining_status</strong></h3>

<p>Get the mining status of the daemon.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs:</p>

<ul>
  <li><em>active</em> - boolean; States if mining is enabled (<code class="highlighter-rouge">true</code>) or disabled (<code class="highlighter-rouge">false</code>).</li>
  <li><em>address</em> - string; Account address daemon is mining to. Empty if not mining.</li>
  <li><em>is_background_mining_enabled</em> - boolean; States if the mining is running in background (<code class="highlighter-rouge">true</code>) or foreground (<code class="highlighter-rouge">false</code>).</li>
  <li><em>pow_algorithm</em> - string; Algorithm that is in use.</li>
  <li><em>speed</em> - unsigned int; Mining power in hashes per seconds.</li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good. Any other value means that something went wrong.</li>
  <li><em>threads_count</em> - unsigned int; Number of running mining threads.</li>
</ul>

<p>Example while mining:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/mining_status -H 'Content-Type: application/json'

{
  "active": true,
  "address": "47xu3gQpF569au9C2ajo5SSMrWji6xnoE5vhr94EzFRaKAGw6hEGFXYAwVADKuRpzsjiU1PtmaVgcjUJF89ghGPhUXkndHc",
  "is_background_mining_enabled": false,
  "speed": 20,
  "status": "OK",
  "threads_count": 1
}
</code></pre></div></div>

<p>Example while not mining:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/mining_status -H 'Content-Type: application/json'

{
  "active": false,
  "address": "",
  "is_background_mining_enabled": false,
  "speed": 0,
  "status": "OK",
  "threads_count": 0
}
</code></pre></div></div>
<hr />
<h3 id="save_bc"><strong>/save_bc</strong></h3>

<p>Save the blockchain. The blockchain does not need saving and is always saved when modified, however it does a sync to flush the filesystem cache onto the disk for safety purposes against Operating System or Harware crashes.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs:</p>

<ul>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good. Any other value means that something went wrong.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/save_bc -H 'Content-Type: application/json'

{
  "status": "OK"
}
</code></pre></div></div>
<hr />
<h3 id="get_peer_list"><strong>/get_peer_list</strong></h3>

<p>Get the known peers list.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs:</p>

<ul>
  <li><em>gray_list</em> - array of offline <em>peer</em> structure as follows:
    <ul>
      <li><em>host</em> - unsigned int; IP address in integer format</li>
      <li><em>id</em> - string; Peer id</li>
      <li><em>ip</em> - unsigned int; IP address in integer format</li>
      <li><em>last_seen</em> - unsigned int; unix time at which the peer has been seen for the last time</li>
      <li><em>port</em> - unsigned int; TCP port the peer is using to connect to the Safex network.</li>
    </ul>
  </li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good. Any other value means that something went wrong.</li>
  <li><em>white_list</em> - array of online <em>peer</em> structure, as above.</li>
</ul>

<p>Example (truncated lists):</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/get_peer_list -H 'Content-Type: application/json'

{
  "gray_list": [{
    "host": "640304833",
    "id": 5345237316225602120,
    "ip": 640304833,
    "last_seen": 1525540510,
    "port": 18080
  },{
    "host": "2183731038",
    "id": 14955030573998424430,
    "ip": 2183731038,
    "last_seen": 1525540499,
    "port": 28080
  }, ...
  ],
  "status": "OK",
  "white_list": [{
    "host": "1221637955",
    "id": 10354694710033118926,
    "ip": 1221637955,
    "last_seen": 1525540511,
    "port": 18080
  },{
    "host": "1780407354",
    "id": 17193661050352240890,
    "ip": 1780407354,
    "last_seen": 1525540510,
    "port": 18080
  }, ...
  ]
}
</code></pre></div></div>
<hr />
<h3 id="set_log_hash_rate"><strong>/set_log_hash_rate</strong></h3>

<p>Set the log hash rate display mode.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>visible</em> - boolean; States if hash rate logs should be visible (<code class="highlighter-rouge">true</code>) or hidden (<code class="highlighter-rouge">false</code>)</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good. Any other value means that something went wrong.</li>
</ul>

<p>Example while mining:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/set_log_hash_rate -d '{"visible":true}' -H 'Content-Type: application/json'

{
  "status": "OK"
}
</code></pre></div></div>

<p>Error while not mining:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/set_log_hash_rate -d '{"visible":true}' -H 'Content-Type: application/json'

{
  "status": "NOT MINING"
}
</code></pre></div></div>
<hr />
<h3 id="set_log_level"><strong>/set_log_level</strong></h3>

<p>Set the daemon log level.
By default, log level is set to <code class="highlighter-rouge">0</code>.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>level</em> - integer; daemon log level to set from <code class="highlighter-rouge">0</code> (less verbose) to <code class="highlighter-rouge">4</code> (most verbose)</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good. Any other value means that something went wrong.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/set_log_level -d '{"level":1}' -H 'Content-Type: application/json'

{
  "status": "OK"
}
</code></pre></div></div>
<hr />
<h3 id="set_log_categories"><strong>/set_log_categories</strong></h3>

<p>Set the daemon log categories.
Categories are represented as a comma separated list of <code class="highlighter-rouge">&lt;Category&gt;:&lt;level&gt;</code> (similarly to syslog standard <code class="highlighter-rouge">&lt;Facility&gt;:&lt;Severity-level&gt;</code>), where:</p>
<ul>
  <li><em>Category</em>  is one of the following:
    <ul>
      <li><em>*</em> - All facilities</li>
      <li><em>default</em></li>
      <li><em>net</em></li>
      <li><em>net.http</em></li>
      <li><em>net.p2p</em></li>
      <li><em>logging</em></li>
      <li><em>net.throttle</em></li>
      <li><em>blockchain.db</em></li>
      <li><em>blockchain.db.lmdb</em></li>
      <li><em>bcutil</em></li>
      <li><em>checkpoints</em></li>
      <li><em>net.dns</em></li>
      <li><em>net.dl</em></li>
      <li><em>i18n</em></li>
      <li><em>perf</em></li>
      <li><em>stacktrace</em></li>
      <li><em>updates</em></li>
      <li><em>account</em></li>
      <li><em>cn</em></li>
      <li><em>difficulty</em></li>
      <li><em>hardfork</em></li>
      <li><em>miner</em></li>
      <li><em>blockchain</em></li>
      <li><em>txpool</em></li>
      <li><em>cn.block_queue</em></li>
      <li><em>net.cn</em></li>
      <li><em>daemon</em></li>
      <li><em>debugtools.deserialize</em></li>
      <li><em>debugtools.objectsizes</em></li>
      <li><em>device.ledger</em></li>
      <li><em>wallet.gen_multisig</em></li>
      <li><em>multisig</em></li>
      <li><em>bulletproofs</em></li>
      <li><em>ringct</em></li>
      <li><em>daemon.rpc</em></li>
      <li><em>wallet.simplewallet</em></li>
      <li><em>WalletAPI</em></li>
      <li><em>wallet.ringdb</em></li>
      <li><em>wallet.wallet2</em></li>
      <li><em>wallet.rpc</em></li>
      <li><em>tests.core</em></li>
    </ul>
  </li>
  <li><em>Level</em> is one of the following:
    <ul>
      <li><em>FATAL</em> - higher level</li>
      <li><em>ERROR</em></li>
      <li><em>WARNING</em></li>
      <li><em>INFO</em></li>
      <li><em>DEBUG</em></li>
      <li><em>TRACE</em> - lower level
A level automatically includes higher level.
By default, categories are set to <code class="highlighter-rouge">*:WARNING,net:FATAL,net.p2p:FATAL,net.cn:FATAL,global:INFO,verify:FATAL,stacktrace:INFO,logging:INFO,msgwriter:INFO</code>.
Setting the categories to "" prevent any logs to be outputed.</li>
    </ul>
  </li>
</ul>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>categories</em> - string; Optional, daemon log categories to enable</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>categories</em> - string; daemon log enabled categories</li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good. Any other value means that something went wrong.</li>
</ul>

<p>Example to set all facilities to Security Level <code class="highlighter-rouge">Info</code>:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/set_log_categories -d '{"categories": "*:INFO"}' -H 'Content-Type: application/json'

{
  "categories": "*:INFO",
  "status": "OK"
}
</code></pre></div></div>

<p>Example without input to set the default categories:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/set_log_categories -H 'Content-Type: application/json'

{
  "categories": "*:WARNING,net:FATAL,net.p2p:FATAL,net.cn:FATAL,global:INFO,verify:FATAL,stacktrace:INFO,logging:INFO,msgwriter:INFO",
  "status": "OK"
}
</code></pre></div></div>
<hr />
<h3 id="get_transaction_pool"><strong>/get_transaction_pool</strong></h3>

<p>Show information about valid transactions seen by the node but not yet mined into a block, as well as spent key image information for the txpool in the node's memory.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs:</p>

<ul>
  <li><em>spent_key_images</em> - List of spent output key images:
    <ul>
      <li><em>id_hash</em> - string; Key image.</li>
      <li><em>txs_hashes</em> - string list; tx hashes of the txes (usually one) spending that key image.</li>
    </ul>
  </li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>transactions</em> - List of transactions in the mempool are not in a block on the main chain at the moment:
    <ul>
      <li><em>blob_size</em> - unsigned int; The size of the full transaction blob.</li>
      <li><em>double_spend_seen</em> - boolean; States if this transaction has been seen as double spend.</li>
      <li><em>do_not_relay</em>; boolean; States if this transaction should not be relayed</li>
      <li><em>fee</em> - unsigned int; The amount of the mining fee included in the transaction, in atomic units.</li>
      <li><em>id_hash</em> - string; The transaction ID hash.</li>
      <li><em>kept_by_block</em> - boolean; States if the tx was included in a block at least once (<code class="highlighter-rouge">true</code>) or not (<code class="highlighter-rouge">false</code>).</li>
      <li><em>last_failed_height</em> - unsigned int; If the transaction validation has previously failed, this tells at what height that occured.</li>
      <li><em>last_failed_id_hash</em> - string; Like the previous, this tells the previous transaction ID hash.</li>
      <li><em>last_relayed_time</em> - unsigned int; Last unix time at which the transaction has been relayed.</li>
      <li><em>max_used_block_height</em> - unsigned int; Tells the height of the most recent block with an output used in this transaction.</li>
      <li><em>max_used_block_id_hash</em> - string; Tells the hash of the most recent block with an output used in this transaction.</li>
      <li><em>receive_time</em> - unsigned int; The Unix time that the transaction was first seen on the network by the node.</li>
      <li><em>relayed</em> - boolean; States if this transaction has been relayed</li>
      <li><em>tx_blob</em> - unsigned int; Hexadecimal blob represnting the transaction.</li>
      <li><em>tx_json</em> - json string; JSON structure of all information in the transaction
      </li>
    </ul>
  </li>
</ul>

<p>Example (Note: Some lists in the returned information have been truncated for display reasons):</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/get_transaction_pool -H 'Content-Type: application/json'

{
  "spent_key_images": [{
    "id_hash": "0e595fc9701bf18114f21a63e7fd8d64d53ec92b23ba56334f93beb88d2aa6d2",
    "txs_hashes": ["d20f40c421ee128c0f4c0ff725fc95c1c538b0d6aad06801cbf770a3421e5166"]
  },{
    "id_hash": "33bbfaf2648aece0ecb4069b40f4c84bfc393bbbc30b67826f117b85e5f0a006",
    "txs_hashes": ["d20f40c421ee128c0f4c0ff725fc95c1c538b0d6aad06801cbf770a3421e5166"]
  },{
    "id_hash": "5f3821e41d28e648865e951c2fc8d3b6490d0a438fa7b9d3628ada2c1bb004d9",
    "txs_hashes": ["d20f40c421ee128c0f4c0ff725fc95c1c538b0d6aad06801cbf770a3421e5166"]
  },{
    "id_hash": "6398178e1b8826f8c821722bed665c8f01f7a0ccf40ec53262a60cf4bb61dbd9",
    "txs_hashes": ["d20f40c421ee128c0f4c0ff725fc95c1c538b0d6aad06801cbf770a3421e5166"]
  },{
    "id_hash": "7598be9afdc2c8ef8531f7e30422c4b5dad03b770ef791ac87430ad322389f0b",
    "txs_hashes": ["d20f40c421ee128c0f4c0ff725fc95c1c538b0d6aad06801cbf770a3421e5166"]
  },{
    "id_hash": "7773126322a4f714707d97988cd1d8135abc6cc0414453aa4239e3fa420891a8",
    "txs_hashes": ["d20f40c421ee128c0f4c0ff725fc95c1c538b0d6aad06801cbf770a3421e5166"]
  }],
  "status": "OK",
  "transactions": [{
    "blob_size": 3163,
    "do_not_relay": false,
    "double_spend_seen": false,
    "fee": 1343000000,
    "id_hash": "d20f40c421ee128c0f4c0ff725fc95c1c538b0d6aad06801cbf770a3421e5166",
    "kept_by_block": false,
    "last_failed_height": 0,
    "last_failed_id_hash": "0000000000000000000000000000000000000000000000000000000000000000",
    "last_relayed_time": 1616508250,
    "max_used_block_height": 664366,
    "max_used_block_id_hash": "100bf3d42bf4fd74f7fb82274dbb2d8c3a1d88d89d7f1ed7b0ea0f740c7b875b",
    "receive_time": 1616508250,
    "relayed": true,
    "tx_blob": "...",
    "tx_json": "{\n  \"version\": 1, \n  \"unlock_time\": 0, \n  \"vin\": [ {\n      \"key\": {\n        \"amount\": 9000000000, \n        \"key_offsets\": [ 146166, 24673, 42334, 136, 15, 3\n        ], \n        \"k_image\": \"7773126322a4f714707d97988cd1d8135abc6cc0414453aa4239e3fa420891a8\"\n      }\n    }, {\n      \"key\": {\n        \"amount\": 9000000000, \n        \"key_offsets\": [ 122635, 238, 90407, 26, 15, 15\n        ], \n        \"k_image\": \"7598be9afdc2c8ef8531f7e30422c4b5dad03b770ef791ac87430ad322389f0b\"\n      }\n    }, {\n      \"key\": {\n        \"amount\": 400000000, \n        \"key_offsets\": [ 29294, 64281, 10907, 41641, 25, 15\n        ], \n        \"k_image\": \"6398178e1b8826f8c821722bed665c8f01f7a0ccf40ec53262a60cf4bb61dbd9\"\n      }\n    }, {\n      \"key\": {\n        \"amount\": 2000000000000, \n        \"key_offsets\": [ 76944, 53311, 11886, 6993, 113, 319\n        ], \n        \"k_image\": \"5f3821e41d28e648865e951c2fc8d3b6490d0a438fa7b9d3628ada2c1bb004d9\"\n      }\n    }, {\n      \"key\": {\n        \"amount\": 800000000, \n        \"key_offsets\": [ 80292, 46520, 18020, 60281, 7, 19\n        ], \n        \"k_image\": \"33bbfaf2648aece0ecb4069b40f4c84bfc393bbbc30b67826f117b85e5f0a006\"\n      }\n    }, {\n      \"key\": {\n        \"amount\": 3000000, \n        \"key_offsets\": [ 1865, 2032, 612, 3, 1, 2\n        ], \n        \"k_image\": \"0e595fc9701bf18114f21a63e7fd8d64d53ec92b23ba56334f93beb88d2aa6d2\"\n      }\n    }\n  ], \n  \"vout\": [ {\n      \"amount\": 100000000000, \n      \"token_amount\": 0, \n      \"target\": {\n        \"key\": \"a9f6e5a01d972736ccf27276117cc87eb28a7be688855f0b91d8cadabc113d82\"\n      }\n    }, {\n      \"amount\": 60000000, \n      \"token_amount\": 0, \n      \"target\": {\n        \"key\": \"b2b17b6ce87d8313e0761413b509425f5fe36a1b4fe5435b2e6cca9907c7f725\"\n      }\n    }, {\n      \"amount\": 10000000000, \n      \"token_amount\": 0, \n      \"target\": {\n        \"key\": \"851d2b0819ff44285194d5ad955c2cc7b9fa82b457969b1b22f6ad6a9542dfe0\"\n      }\n    }, {\n      \"amount\": 60000000000, \n      \"token_amount\": 0, \n      \"target\": {\n        \"key\": \"c656f2961120271f8390c5a261b96989197dcaf93578730ca030d1fec5a0b147\"\n      }\n    }, {\n      \"amount\": 800000000, \n      \"token_amount\": 0, \n      \"target\": {\n        \"key\": \"1d689d0ffb7ffeae430e7ff919b9b4fe47b445683d12729a4335fff7d093504e\"\n      }\n    }, {\n      \"amount\": 500000000000, \n      \"token_amount\": 0, \n      \"target\": {\n        \"key\": \"99f3e596201a87ce7758b02f588ac1a6adc63703731d6abc4472cd333587d034\"\n      }\n    }, {\n      \"amount\": 1000000000000, \n      \"token_amount\": 0, \n      \"target\": {\n        \"key\": \"e940d0009dd1bbc6d9b3e9265b299dc90e066008604fe5a32ce1d8025c4e079e\"\n      }\n    }, {\n      \"amount\": 60000000000, \n      \"token_amount\": 0, \n      \"target\": {\n        \"key\": \"6afe9125b576bd639f6fc29f350bdfc72fadd1241e67a32a4612c5f4d682931a\"\n      }\n    }, {\n      \"amount\": 60000000000, \n      \"token_amount\": 0, \n      \"target\": {\n        \"key\": \"7b0908eb0ce0cc2cdd03fddd579654ccb0be44ed143479fbbbc10d98fe7d0c2d\"\n      }\n    }, {\n      \"amount\": 100000000000, \n      \"token_amount\": 0, \n      \"target\": {\n        \"key\": \"1a03184fe72241074774de58abe5e538ea9fe51f07b168462088fb5231e84efe\"\n      }\n    }, {\n      \"amount\": 100000000000, \n      \"token_amount\": 0, \n      \"target\": {\n        \"key\": \"5e0531ebedd0681ce649e8d7c249b9782eebf7cf54072195c5695d48b716a976\"\n      }\n    }, {\n      \"amount\": 7000000000, \n      \"token_amount\": 0, \n      \"target\": {\n        \"key\": \"8ea6580a65d0030836f3bed94588176d84fe1aecfeb8ea8ba282715a376a59a1\"\n      }\n    }, {\n      \"amount\": 20000000000, \n      \"token_amount\": 0, \n      \"target\": {\n        \"key\": \"94f23737484b0f61f6afc7a2d92c8c13cc85c2d137ea608e0c3fa031b351350e\"\n      }\n    }\n  ], \n  \"extra\": [ 1, 54, 28, 85, 136, 1, 177, 47, 215, 74, 133, 47, 131, 134, 49, 88, 174, 16, 216, 129, 154, 59, 227, 50, 47, 69, 125, 215, 200, 81, 131, 185, 32\n  ], \n  \"signatures\": [ \"89f606711aac715898705ea21101434ab0bd1668ed258589b923972425002e07696185da84713cc14f34bf0ee5076555e21cc0caaf077454d759a850c530af03df046c98cfb470e3dc49739ccf49147b208bfe62443af5c3b86066e748c5be083b6089a1f7eff54d2f48ab2576a8e6ceebe279d5e6bf3658f56a2bebee95370e9852a7344469a8c7b63a8f0c45debc7692373da4bf98a7469a361ebf7ac66b01464f13903038e937ee6bfced8365f883ae16b6e660710b2f02a3bb160aba240b02b27390c3821d360bca3cc93a264ad26f367bc61ee3b614afa79be340441a0ff3a2e205375dc3d36908834e818f9cd94e082f7a0f2b18cfbe0c33c25fd59e0dd350a542678fa2075d71d4caf23aaefda7a75b32a69ea89331e159f457f36906dcc6e993aaa5f22bf39fa3f8c4c10308fd29b06e29d40a6236aa2b49512eb2038731f88e1e70604ad900858cbd9b51f273be06933a7acbdf456dc48b86f8fa05e6eeb1d37f7fb934dcdbb4c9b913839a079b6e15e29a7abb11185ea2d2388904\", \"4e53ba794bec525822071de1d1339101efee31690eaa9b54c9eee8adcaa348053d4b62cc126959ec16e3400b97e6f247f289d83189ae0919a70af1de8db0170aa35e8ed796eeb34f0ee20dfdd448212e6bcec5618801806d589a419995a7e903372511cbead1b6857f546e5618e257a743f01e39938d3ddb16da17fdbb9635013733d00139404ab3b31505239e85236983dab153859848fd41da41975abda804a4b5e585a03473e349526567b0ac1db447508a81547b3333ad4a45e617c91b0f26c6007b504596e0cfa16ec31fe519263976588468e18a97efe6f66258a99b05453862a9c75dedb8781fa177be27938760d17f52507757f4147276921299d507c286f5f113f45216aa7f94493fa1eacd843af32629394043dc2e8badcf4ff709fde76c20ce952e9b99c2df51d9712f52865b676dec360930b5b13fe3f57a6b07d53a2163c7ff5ec44e1ae70dbdebc1db0d75f5ad1fa27380cbd6e4e5dd4dd3065cb3913f3dbd4531b0b8c8e4d3cfe20bd6e259fef412fa424599267de1d8420d\", \"ad1061da360e7715db4ac1240728633d298ef40c5e1f64b4a55506a117de330d837390eb48fcbdface38df67147f3d60814a869f82403044248ae72cc8d7480cf1bfdf75c1b9921c26fb6c394a78224986833536abc38bbe429534a94c21ae085d6e86a8bdb52eb5bcae80ac5b1d2747165d09567f76caee20ba61a70fcece016c784d9d5745c2042466fb05281afd73e7f258a616cd03fc56bb2fccf68edd02121d4a60885ae643cb947742a69ab0118d9828106817d155bf8d7907edd168027f54faeb662a55f0c22bc9b466db9ec859608c54ecb89f833494be5c51964b0a9c51cd52c3e7c0977e5e1dcf5480abcf95ace20cdde92af0e33e97fabfdd3d039924d5ae072d5f3399c35988afa07484dee1a2d63953c88827ac6d1770fc2200bf234755aaa2f0929d2f2ecaf4d1b7ece0f89763b8c0df18d614490044b7cc032740b67ba85be8268fc9634cb33cb82a4f50b0e95277caf46bb810f9e2d80705b314cf509d3607724d3f1d7c10d1169d10c0e513b5f4cdd5a2760090b1c31708\", \"df039f9d6af2aac93acdec08c4ef837680250bd688ef2363b21442cf2b792e0acab8ef0b0de95c822f3fbc6a4a43f6fd6899879ff974a61eac0934342def1502e29cd709d3b1ac1d8fab8d4366901f1eec8bad52af792e5e0589a8131ea39b007263f3cd26969265d0470d53faf6bd2d807670d0ce7ecd44b5e261d94b22e40ea7e24087fb8322f9747433d9042f33f29822019695398da02eea35e77d2f550a9bf42cb2353eba68820874ce1c519b41a764fb8922dbcadeb964df16db178b0c49ab8a83df5973d620718a0b7f7e16a5201b4c8cee5e637079802b99c89c9204c48f33e59de8398c82d7d63ae37104cd8b28c54a78a22bc9ead8bd27da86c3079b819110a2e0be3f1d19e7b52bf42e0ab28a17925907a2af3f747c4c8800fb0a1903b2f959da7a241c20cef8cedbd8a0cc6bcc3d9e6a2d71a921f8d32fbb78097fe46b15ce9fb6548eeaa26ad8339bfe8b94e7368d11d19349b51bf430588e0ec57f4a47b205cdaa73a254c2fdd5edc36a44b30bfc760990a740a5be1582b805\", \"e43665e7bcac5d43b3fc52b076885e2af0324b7132e832209fd37ca60288fb0724955ba0f13c53ad782200e9b2d10075fe43e787e8b1d338542dc46c91a5d40bcbd88c40300bf1cfae06d7cbe027d2b08bbb7f0b06f28ba1b2757e0d70562402a1513e2fe5d44e091bb733e1e01c7ccc1033774ac263fdd590fa1b08f6832b09205dc4c41aceb890575dfbf7cf154cf161ffa584049c72b680282e69766d8a0d04926b62eadafac2a77a989b1e1e63a39a13fbbf10bf7a6c8654c2454aeca008ac7b235b7a7046f417859b8e54c5882be11f40aa90afe013d4773c83bb828c00de1d3aec7e5b036a8005a036ddad89a03b5d5ffc60a572dbbce37319142b3307f0016885496ca3b663fdb083ca4b7de20df52102b88d4b63c2ce632752a3300afded148125a1b13f235bc6a23658133d7eef3b6ef928ec3f81fd4c70b0cbfa05b93fa4342b939709a1b346f4925d640de7168fa14ac49a9ef02ca7475cdb9f05336f822ef24da27a1c9107fb5a91fc4637f212ecdb734acc62a085fe4618e905\", \"8b5ad9dd558a6bf114b620c8dfcdc1b3d4900e9f8e720a684ff52021dc138e0002a129914f6c3302f8487239973faba3562428b6f2b565cc1edca050c6083500bca2dbe15e0c6944a6aacf76c03bcd17e5c4d253f4bf3a310e68cc6958897603ebf4947e6f291e75cecba9aefeb6a142bcca4829b8c99c7aef8c4411f582fc01759c0948b9c1af7c858da768b18ddc00b110fd5f862b967d07ed03eeb353c906ed12c94c309e1ed88c952658cbf62aa7801a42043609c6d9ace7c9ab6160e509c4699dadc1489fcb73be348c5492f1ba86e1244631fb357faa39beb50fc69a000a138068d9c59fad5b3c119c6c1ba1d45d0f42e2fe5521aa7ee0e2fce13acf08ba6cd4300dcd91ab8392781c4794e703c5ab8fc586349c80fbd588df96b7980d89baab83188a1a01613d82a94c05f7f3c5eb6cc034f04e0e6aff5dad50d863051d7230b94795cc3c2dc8ab8f0febf39615a7e4ca2baa743debd6c565d02f3e046bc3eeea200792566c39a0866b696516012ba5ca2f81bd6881b5df6aa1e6b602\"]\n}"
  }],
  "untrusted": false
}
</code></pre></div></div>
<hr />
<h3 id="get_transaction_pool_hashesbin"><strong>/get_transaction_pool_hashes.bin</strong></h3>

<p>Get hashes from transaction pool. Binary request.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs:</p>

<ul>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>tx_hashes</em> - binary array of transaction hashes.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/get_transaction_pool_hashes.bin -H 'Content-Type: application/json'

{
  "status": "OK",
  "tx_hashes": " ... ",
  "untrusted": false
}
</code></pre></div></div>
<hr />
<h3 id="get_transaction_pool_stats"><strong>/get_transaction_pool_stats</strong></h3>

<p>Get the transaction pool statistics.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs:</p>

<ul>
  <li><em>pool_stats</em> - Structure as follows:
    <ul>
      <li><em>bytes_max</em> - unsigned int; Max transaction size in pool</li>
      <li><em>bytes_med</em> - unsigned int; Median transaction size in pool</li>
      <li><em>bytes_min</em> - unsigned int; Min transaction size in pool</li>
      <li><em>bytes_total</em> - unsigned int; total size of all transactions in pool</li>
      <li><em>histo</em> - structure <em>txpool_histo</em> as follows:
        <ul>
          <li><em>txs</em> - unsigned int; number of transactions</li>
          <li><em>bytes</em> - unsigned int; size in bytes.</li>
        </ul>
      </li>
      <li><em>histo_98pc</em> unsigned int; the time 98% of txes are "younger" than</li>
      <li><em>num_10m</em> unsigned int; number of transactions in pool for more than 10 minutes</li>
      <li><em>num_double_spends</em> unsigned int; number of double spend transactions</li>
      <li><em>num_failing</em> unsigned int; number of failing transactions</li>
      <li><em>num_not_relayed</em> unsigned int; number of non-relayed transactions</li>
      <li><em>oldest</em> unsigned int; unix time of the oldest transaction in the pool</li>
      <li><em>txs_total</em> unsigned int; total number of transactions.</li>
    </ul>
  </li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/get_transaction_pool_stats -H 'Content-Type: application/json'

{
  "pool_stats": {
    "bytes_max": 47222,
    "bytes_med": 13290,
    "bytes_min": 13092,
    "bytes_total": 449511,
    "fee_total": 289715320000,
    "histo": "\t▒'▒5▒4▒\/▒▒▒$3",
    "histo_98pc": 0,
    "num_10m": 18,
    "num_double_spends": 1,
    "num_failing": 17,
    "num_not_relayed": 0,
    "oldest": 1525457001,
    "txs_total": 26
  },
  "status": "OK",
  "untrusted": false
}
</code></pre></div></div>
<hr />
<h3 id="stop_daemon"><strong>/stop_daemon</strong></h3>

<p>Send a command to the daemon to safely disconnect and shut down.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs:</p>

<ul>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/stop_daemon -H 'Content-Type: application/json'

{
  "status": "OK"
}
</code></pre></div></div>
<hr />
<h3 id="get_info-not-json"><strong>/get_info (not JSON)</strong></h3>

<p>This method is a convenient backward support and should not be used anymore. See <a href="#get_info">get_info</a> JSON RPC for details.</p>

<p>Alias:</p>

<ul>
  <li><em>/getinfo</em></li>
  <li><em>get_info</em></li>
</ul>

<hr />
<h3 id="get_staked_tokens"><strong>/get_staked_tokens</strong></h3>

<p>Get amount of staked tokens for given interval or current one</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>interval</em> - unsigned int; Interval we want to get amount of staked tokens or starting interval if end is also given.</li>
  <li><em>end</em> - unsigned int; Interval until when we want the info. </li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>pairs</em> - array of <em>result_t</em> structure as follows:
    <ul>
      <li><em>interval</em> - unsigned int;</li>
      <li><em>amount</em> - unsigned int;</li>
    </ul>
  </li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/get_staked_tokens -d '{"interval": 661, "end": 665}'  -H 'Content-Type: application/json'
{
  "pairs": [{
    "amount": 645315040000000000,
    "interval": 661
  },{
    "amount": 645315040000000000,
    "interval": 662
  },{
    "amount": 640315040000000000,
    "interval": 663
  },{
    "amount": 640315040000000000,
    "interval": 664
  }],
  "status": ""
}
</code></pre></div></div>



<hr />
<h3 id="get_interest_map"><strong>/get_interest_map</strong></h3>

<p>Get amount of Safex cash each staked token can collect for each interval.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>begin_interval</em> - unsigned int;</li>
  <li><em>end_interval</em> - unsigned int;</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>interest_per_interval</em> - array of <em>result_t</em> structure as follows:
    <ul>
      <li><em>interval</em> - unsigned int;</li>
      <li><em>cash_per_token</em> - unsigned int;</li>
    </ul>
  </li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/get_interest_map -d '{"begin_interval": 607, "end_interval": 615}'  -H 'Content-Type: application/json'

{
  "interest_per_interval": [{
    "cash_per_token": 0,
    "interval": 607
  },{
    "cash_per_token": 0,
    "interval": 608
  },{
    "cash_per_token": 0,
    "interval": 609
  },{
    "cash_per_token": 15966,
    "interval": 610
  },{
    "cash_per_token": 1115,
    "interval": 611
  },{
    "cash_per_token": 0,
    "interval": 612
  },{
    "cash_per_token": 0,
    "interval": 613
  },{
    "cash_per_token": 38448,
    "interval": 614
  },{
    "cash_per_token": 0,
    "interval": 615
  }],
  "status": "OK"
}
</code></pre></div></div>


<hr />
<h3 id="get_network_fee"><strong>/get_network_fee</strong></h3>

<p>Get amount of network fee collected for given interval or domain of intervals</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>interval</em> - unsigned int; Interval we want to get amount of network fee or starting interval if end is also given.</li>
  <li><em>end</em> - unsigned int; Interval until when we want the info. </li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>pairs</em> - array of <em>result_t</em> structure as follows:
    <ul>
      <li><em>interval</em> - unsigned int;</li>
      <li><em>amount</em> - unsigned int;</li>
    </ul>
  </li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/get_network_fee -d '{"interval": 609, "end": 615}'  -H 'Content-Type: application/json'

{
  "pairs": [{
    "amount": 0,
    "interval": 609
  },{
    "amount": 350000000000,
    "interval": 610
  },{
    "amount": 25000000000,
    "interval": 611
  },{
    "amount": 0,
    "interval": 612
  },{
    "amount": 0,
    "interval": 613
  },{
    "amount": 1165000000000,
    "interval": 614
  }],
  "status": "OK"
}
</code></pre></div></div>

<hr />
<h3 id="get_safex_account_info"><strong>/get_safex_account_info</strong></h3>

<p>Get Safex account info for given username</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>username</em> - string;</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>pkey</em> - string; Account public key </li>
  <li><em>account_data</em> - string; Account description </li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/get_safex_account_info -d '{"username": "king"}'  -H 'Content-Type: application/json'

{
  "account_data": "selling accounts",
  "pkey": "d4cd18343d06d8e6a167989c1405acb7c31c3158208ed1719548f16f8505b186",
  "status": "OK"
}
</code></pre></div></div>

<hr />
<h3 id="get_safex_accounts"><strong>/get_safex_accounts</strong></h3>

<p>Get list of all Safex accounts on the blockchain</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>


<p>Outputs:</p>

<ul>
  <li><em>accounts</em> - array of <em>entry</em> structure as follows:
    <ul>
      <li><em>username</em> - string;</li>
      <li><em>description</em> - string;</li>
    </ul>
  </li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
</ul>


<hr />
<h3 id="get_safex_offers"><strong>/get_safex_offers</strong></h3>

<p>Get list of all Safex offers on the blockchain or all offers by a given seller</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>seller</em> - string;</li>
</ul>


<p>Outputs:</p>

<ul>
  <li><em>offers</em> - array of <em>entry</em> structure as follows:
    <ul>
      <li><em>title</em> - string;</li>
      <li><em>quantity</em> - unsigned int;</li>
      <li><em>price</em> - unsigned int;</li>
      <li><em>min_sfx_price</em> - unsigned int;</li>
      <li><em>description</em> - array of unsigned int;</li>
      <li><em>active</em> - boolean;</li>
      <li><em>price_peg_used</em> - boolean;</li>
      <li><em>shipping</em> - array of unsigned int;</li>
      <li><em>offer_id</em> - string;</li>
      <li><em>price_peg_id</em> - string;</li>
      <li><em>seller</em> - string;</li>
      <li><em>seller_address</em> - string;</li>
      <li><em>min_sfx_price</em> - unsigned int;</li>
      <li><em>height</em> - unsigned int;</li>
    </ul>
  </li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
</ul>

<hr />
<h3 id="get_safex_ratings"><strong>/get_safex_ratings</strong></h3>

<p>Get list of all Safex ratings for a given offer on the blockchain</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>offer_id</em> - crypto::hash;</li>
</ul>


<p>Outputs:</p>

<ul>
  <li><em>offer_id</em> - crypto::hash;</li>
  <li><em>ratings</em> - array of <em>entry</em> structure as follows:
    <ul>
      <li><em>comment</em> - string;</li>
      <li><em>star_rating</em> - unsigned int;</li>
    </ul>
  </li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
</ul>

<hr />
<h3 id="get_safex_price_pegs"><strong>/get_safex_price_pegs</strong></h3>

<p>Get list of all Safex price pegs or all for a given currency on the blockchain</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>currency</em> - string;</li>
</ul>


<p>Outputs:</p>

<ul>
  <li><em>price_pegs</em> - array of <em>entry</em> structure as follows:
    <ul>
      <li><em>title</em> - string;</li>
      <li><em>price_peg_id</em> - string;</li>
      <li><em>creator</em> - string;</li>
      <li><em>description</em> - array of unsigned int;</li>
      <li><em>currency</em> - string;</li>
      <li><em>rate</em> - unsigned int;</li>
    </ul>
  </li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
</ul>
<hr />
<h3 id="get_limit"><strong>/get_limit</strong></h3>

<p>Get daemon bandwidth limits.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs:</p>

<ul>
  <li><em>limit_down</em> - unsigned int; Download limit in kBytes per second</li>
  <li><em>limit_up</em> - unsigned int; Upload limit in kBytes per second</li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/get_limit -H 'Content-Type: application/json'

{
  "limit_down": 8192,
  "limit_up": 128,
  "status": "OK",
  "untrusted": false
}
</code></pre></div></div>
<hr />
<h3 id="set_limit"><strong>/set_limit</strong></h3>

<p>Set daemon bandwidth limits.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>limit_down</em> - signed int; Download limit in kBytes per second (-1 reset to default, 0 don't change the current limit)</li>
  <li><em>limit_up</em> - signed int; Upload limit in kBytes per second (-1 reset to default, 0 don't change the current limit)</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>limit_down</em> - unsigned int; Download limit in kBytes per second</li>
  <li><em>limit_up</em> - unsigned int; Upload limit in kBytes per second</li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/set_limit -d '{"limit_down": 1024}' -H 'Content-Type: application/json'

{
  "limit_down": 1024,
  "limit_up": 128,
  "status": "OK"
}
</code></pre></div></div>
<hr />
<h3 id="out_peers"><strong>/out_peers</strong></h3>

<p>Limit number of Outgoing peers.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>out_peers</em> - unsigned int; Max number of outgoing peers</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/out_peers -d '{"out_peers": 3232235535}' -H 'Content-Type: application/json'

{
  "status": "OK"
}
</code></pre></div></div>
<hr />
<h3 id="in_peers"><strong>/in_peers</strong></h3>

<p>Limit number of Incoming peers.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>in_peers</em> - unsigned int; Max number of incoming peers</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/out_peers -d '{"in_peers": 3232235535}' -H 'Content-Type: application/json'

{
  "status": "OK"
}
</code></pre></div></div>
<hr />
<h3 id="start_save_graph"><strong>/start_save_graph</strong></h3>

<p>Obsolete. Conserved here for reference.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs:</p>

<ul>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/start_save_graph -H 'Content-Type: application/json'

{
  "status": "OK"
}
</code></pre></div></div>
<hr />
<h3 id="stop_save_graph"><strong>/stop_save_graph</strong></h3>

<p>Obsolete. Conserved here for reference.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs: <em>None</em>.</p>

<p>Outputs:</p>

<ul>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
</ul>

<p>Example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>$ curl http://127.0.0.1:17402/stop_save_graph -H 'Content-Type: application/json'

{
  "status": "OK"
}
</code></pre></div></div>
<hr />
<h3 id="get_outs"><strong>/get_outs</strong></h3>

<p>Get outputs.</p>

<p>Alias: <em>None</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>outputs</em> - array of structure <em>get_outputs_out</em> as follows:
    <ul>
      <li><em>amount</em> - unsigned int;</li>
      <li><em>index</em> - unsigned int;</li>
    </ul>
  </li>
  <li><em>out_type</em> - tx_out_type </li>
  <li><em>out_type_as_int</em> - unsigned int (used when sending from from generic command. If this field is present, out_type is overriden) </li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>outs</em> - array of structure <em>outkey</em> as follows:
    <ul>
      <li><em>height</em> - unsigned int; block height of the output</li>
      <li><em>key</em> - String; the public key of the output</li>
      <li><em>mask</em> - String</li>
      <li><em>txid</em> - String; transaction id</li>
      <li><em>unlocked</em> - boolean; States if output is locked (<code class="highlighter-rouge">false</code>) or not (<code class="highlighter-rouge">true</code>)</li>
    </ul>
  </li>
  <li><em>status</em> - string; General RPC error code. "OK" means everything looks good.</li>
  <li><em>untrusted</em> - boolean; States if the result is obtained using the bootstrap mode, and is therefore not trusted (<code class="highlighter-rouge">true</code>), or when the daemon is fully synced (<code class="highlighter-rouge">false</code>).</li>
</ul>
