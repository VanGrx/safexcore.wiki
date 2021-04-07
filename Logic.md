### Verification of incoming transactions

Upon receiving of _NOTIFY_NEW_TRANSACTIONS_ request message from other node using p2p message overlay, p2p payload handler _t_cryptonote_protocol_handler::handle_notify_new_transactions_ callback is executed. Following verifications are performed:

* Handler checks if p2p connection with the remote peer is in _cryptonote_connection_context::state_normal_
* local t_cryptonote_protocol_handler status is synchronized
* continue with processing binary transaction blob list from _NOTIFY_NEW_TRANSACTIONS_ request. One by one, transactions are forwarded to _cryptonote::core::handle_incoming_tx_ with verification context as return value. If verification of new transaction fails, connection with the remote peer is dropped, as peer node seems to be unreliable. _Handle_notify_new_transactions_ also keeps list of transactions that should be relayed. In case that some of the transactions from the incoming _NOTIFY_NEW_TRANSACTIONS_ list should be relayed further, at the end of the handler _t_cryptonote_protocol_handler<t_core>::relay_transactions_ is called. _Cryptonote::core_ transaction pool (class _cryptonote::tx_memory_pool_) keeps info if transaction from the txpool is relayed.

_Cryptonote::core::handle_incoming_tx_, _core::handle_incoming_txs_ implements handling process of incoming transactions. To increase speed of transaction verification, _core::handle_incoming_txs_ uses _tools::threadpool_ to process incoming transactions in parallel, calling in separate thread _core::handle_incoming_tx_pre_ to check each transaction: 
* transaction blob is checked for size
* blob is parsed with verification of integrity
* transaction is checked for transaction version
* is transaction on blacklist of bad transactions in _core::bad_semanticds_txes_
* check if transaction hash is already in the database of the transaction pool, current database of transactions in blocks
After all transactions are prechecked, it is, and again tread-pool is activated with _core::handle_incoming_tx_post_ parallel calls:
* check for syntax (currently trivially)
* Semantic check in core::check_tx_semantic
Transaction semantic check:
* check of number of inputs (must not be 0)
* check if input types are supported
* check if output types are valid
* checks for inputs and outputs overflow
* checks that sum of inputs is less or equal the sum of outputs (for both cash and tokens)
* check if transaction size is bigger that current block limit (in that case in is too big to enter the block)
* check if there are not duplicated key image in the utxo inputs of the transaction
* check input keyimages domain
If all this checks are passed, transaction if forwarded to _core::add_new_tx_ call:
* additional check that transaction hash is not already in the transaction pool and transaction database
From there, _tx_memory_pool::add_tx_ is called:
* additional checks for type of tx inputs
* is transaction on the list of timed-out transactions
* is transaction fee larger than zero
* is fee properly calculated (_Blockchain::check_fee_)
* is transaction larger than transaction size limit
* are key images already in the txpool as spent
* check tx outputs (_Blockchain::check_tx_outputs_)
  * Is token whole amount
  * Is valid transaction output type
  * Check validity of out public key
  * Don’t allow bulletproofs
* Check transaction inputs with _Blockchain::check_tx_inputs_
  * Check if minimum mixin is required (currently not used)
  * Check if key images in input are sorted
  * Check if all transaction input types are valid
  * Check if token amount is whole amount
  * Check that there is no more that maximum number of migrated tokens
  * Make sure that txin has valid key offsets
  * Check if input has key image as spent
  * Check every tx input with particular checking function for that type in _Blockchain::check_tx_input
  * Start thread pool to check ring signature or migration signature for relevant inputs with _Blockchain::check_ring_signature_ and _Blockchain::check_migration_signature_
  * Check if max_used_block_height is smaller then database height

If transaction has passed all this check, then it is included in the transaction pool database with _Blockchain::add_txpool_tx_.
