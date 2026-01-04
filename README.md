# base4ee
Identifying Large Nonce Jumps
nonce = w3.eth.get_transaction_count(wallet)
if nonce - last_nonce > 10:
    print("Nonce jump detected")
