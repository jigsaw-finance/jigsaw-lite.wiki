# Holding

[Git Source](https://github.com/jigsaw-finance/jigsaw-lite/blob/d950f9a2ed4deba267f52487b6422c2c6422b2a6/src/Holding.sol)

**Inherits:**
[IHolding](/src/interfaces/IHolding.sol/interface.IHolding.md), ReentrancyGuard, Initializable

**Author:**
Hovooo (@hovooo)

This contract acts as the implementation for clones utilized in the `Staking Manager` Contract,
facilitating the management of user's staked assets and staking operations.

This contract is responsible for managing staking operations within the Jigsaw lite protocol.

Stakers can deposit tokens into the Ion `Pool`s and withdraw them on behalf of the `Holding`.

Additionally, the contract allows for executing generic calls to interact with other contracts,
with restrictions to ensure security and integrity of the protocol.

_This contract inherits functionalities from `ReentrancyGuard` and `Initializable`._

## State Variables

### holdingManager

Address of the `Holding Manager` Contract.

```solidity
address public holdingManager;
```

## Functions

### onlyHoldingManager

Modifier to restrict access to only the `Holding Manager` Contract.

```solidity
modifier onlyHoldingManager();
```

### validAddress

Modifier to check if the provided address is valid.

```solidity
modifier validAddress(address _address);
```

**Parameters**

| Name       | Type      | Description                 |
| ---------- | --------- | --------------------------- |
| `_address` | `address` | to be checked for validity. |

### constructor

To prevent the implementation contract from being used, the \_disableInitializers function is invoked
in the constructor to automatically lock it when it is deployed.

```solidity
constructor();
```

### init

/\*\*

Initializes the contract (instead of a constructor) to be cloned.

```solidity
function init(address _holdingManager) external initializer validAddress(_holdingManager);
```

**Parameters**

| Name              | Type      | Description                                      |
| ----------------- | --------- | ------------------------------------------------ |
| `_holdingManager` | `address` | contract address for handling staking operations |

### unstake

Allows to withdraw a specified amount of tokens to a designated address from Ion `Pool`.

_Only accessible by the `Holding Manager` Contract and protected against reentrancy._

```solidity
function unstake(address _pool, address _to, uint256 _amount) external override onlyHoldingManager nonReentrant;
```

**Parameters**

| Name      | Type      | Description                                                       |
| --------- | --------- | ----------------------------------------------------------------- |
| `_pool`   | `address` | address from which to withdraw underlying assets.                 |
| `_to`     | `address` | address to which the redeemed underlying asset should be sent to. |
| `_amount` | `uint256` | of underlying to redeem for.                                      |

### genericCall

Executes a generic call to interact with another contract.

_This function is restricted to be called only by `Holding Manager` Contract
aimed at mitigating potential risks associated with unauthorized calls._

```solidity
function genericCall(
    address _contract,
    uint256 _value,
    bytes calldata _call
)
    external
    override
    onlyHoldingManager
    nonReentrant
    returns (bool success, bytes memory result);
```

**Parameters**

| Name        | Type      | Description                                        |
| ----------- | --------- | -------------------------------------------------- |
| `_contract` | `address` | address of the target for the call.                |
| `_value`    | `uint256` | of Ether to transfer in the call.                  |
| `_call`     | `bytes`   | ABI-encoded data representing the call to be made. |

**Returns**

| Name      | Type    | Description                                                  |
| --------- | ------- | ------------------------------------------------------------ |
| `success` | `bool`  | A boolean indicating whether the call was successful or not. |
| `result`  | `bytes` | The result of the call as bytes.                             |
