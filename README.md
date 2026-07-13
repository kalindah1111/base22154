# base22154
0x81b057dD6B2bAA9584aE5f129bAd27415A18D1E7
import time
from collections import defaultdict, deque

import numpy as np
from web3 import Web3

RPC_URL = "https://mainnet.base.org"

TRANSFER_TOPIC = Web3.keccak(
    text="Transfer(address,address,uint256)"
).hex()

WINDOW_BLOCKS = 25
HISTORY_WINDOWS = 6
CHANGE_THRESHOLD = 2.5

ZERO = "0x0000000000000000000000000000000000000000"


def decode_address(topic):
    return "0x" + topic.hex()[-40:]


class WindowStats:

    def __init__(self):
        self.sent = 0
        self.received = 0
        self.tokens = set()

    def vector(self):
        return np.array([
            self.sent,
            self.received,
            len(self.tokens)
        ], dtype=float)


def main():

    w3 = Web3(Web3.HTTPProvider(RPC_URL))

    if not w3.is_connected():
        raise RuntimeError("Cannot connect")

    print("Connected to Base")
    print("Detecting behavioral regime changes...\n")

    last_block = w3.eth.block_number

    history = defaultdict(
        lambda: deque(maxlen=HISTORY_WINDOWS)
    )

    while True:

        try:

            current_block = w3.eth.block_number

            if current_block >= last_block + WINDOW_BLOCKS:

                window_stats = defaultdict(WindowStats)

                logs = w3.eth.get_logs({
                    "fromBlock": current_block - WINDOW_BLOCKS,
                    "toBlock": current_block,
                    "topics": [TRANSFER_TOPIC]
                })

                for log in logs:

                    token = log["address"]

                    sender = decode_address(
                        log["topics"][1]
                    )

                    receiver = decode_address(
                        log["topics"][2]
                    )

                    if sender != ZERO:

                        s = window_stats[sender]
                        s.sent += 1
                        s.tokens.add(token)

                    if receiver != ZERO:

                        r = window_stats[receiver]
                        r.received += 1
                        r.tokens.add(token)

                print(
                    f"\nBlocks "
                    f"{current_block-WINDOW_BLOCKS}"
                    f" -> {current_block}"
                )

                for wallet, stats in window_stats.items():

                    history[wallet].append(
                        stats.vector()
                    )

                    if len(history[wallet]) < HISTORY_WINDOWS:
                        continue

                    vectors = np.array(
                        history[wallet]
                    )

                    baseline = vectors[:-1].mean(axis=0)

                    latest = vectors[-1]

                    distance = np.linalg.norm(
                        latest - baseline
                    )

                    if distance >= CHANGE_THRESHOLD:

                        print("⚠️ Regime Change")
                        print("Wallet:", wallet)
                        print(
                            "Distance:",
                            round(distance, 2)
                        )
                        print(
                            "Previous Avg:",
                            baseline.astype(int)
                        )
                        print(
                            "Current:",
                            latest.astype(int)
                        )
                        print()

                last_block = current_block

            time.sleep(3)

        except Exception as e:

            print(e)
            time.sleep(5)


if __name__ == "__main__":
    main()
