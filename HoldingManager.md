# HoldingManager

[Git Source](https://github.com/jigsaw-finance/jigsaw-lite/blob/d950f9a2ed4deba267f52487b6422c2c6422b2a6/src/HoldingManager.sol)

**Inherits:**
[IHoldingManager](/src/interfaces/IHoldingManager.sol/interface.IHoldingManager.md), ReentrancyGuard, AccessControlDefaultAdminRules

**Author:**
Hovooo (@hovooo)

Manages holding creation, management, and interaction for a more secure and dynamic flow.

The `HoldingManager` Contract allows for the creation of holding contracts, unstaking funds from these
holdings, and management of the holding implementation reference.

_This contract inherits functionalities from `ReentrancyGuard` and `AccessControlDefaultAdminRules`._

## State Variables

### STAKING_MANAGER_ROLE

Role allowed to call unstake function on `Holdings`.

```solidity
bytes32 public constant override STAKING_MANAGER_ROLE = keccak256("STAKING_MANAGER");
```

### GENERIC_CALLER_ROLE

Role allowed to perform low level calls on `Holdings`.

```solidity
bytes32 public constant override GENERIC_CALLER_ROLE = keccak256("GENERIC_CALLER");
```

### holdingImplementationReference

Address of holding implementation to be cloned from.

```solidity
address public override holdingImplementationReference;
```

### userHolding

Stores a mapping of each user to their holding.

_returns holding address._

```solidity
mapping(address => address) private userHolding;
```

### holdingToCallerToContractAllowance

Tracks allowances for each generic caller to invoke contracts via a holding contract.

_Structure: holding => generic caller => contract to be invoked => number of invocations allowed._

```solidity
mapping(address => mapping(address => mapping(address => uint256))) private holdingToCallerToContractAllowance;
```

## Functions

### validAddress

Modifier to check if the provided address is valid.

```solidity
modifier validAddress(address _address);
```

**Parameters**

| Name       | Type      | Description                             |
| ---------- | --------- | --------------------------------------- |
| `_address` | `address` | The address to be checked for validity. |

### constructor

Constructor function for initializing the HoldingManager contract.

```solidity
constructor(address _admin) AccessControlDefaultAdminRules(2 days, _admin);
```

**Parameters**

| Name     | Type      | Description                                                  |
| -------- | --------- | ------------------------------------------------------------ |
| `_admin` | `address` | Address of the initial admin who has the DEFAULT_ADMIN_ROLE. |

### setInvocationAllowance

Sets the allowance for a generic caller to invoke specified contracts on behalf of the user
through their holding contract.

Requirements:

- `_genericCaller` must be a valid address.
- `_callableContract` must be a valid address.
- The caller must have a holding contract associated with their address.
- The `_genericCaller` must have the `GENERIC_CALLER_ROLE`.

Effects:

- Updates `_invocationsAllowance` mapping.

Emits:

- Emits an `InvocationAllowanceSet` event upon successful execution.

```solidity
function setInvocationAllowance(
    address _genericCaller,
    address _callableContract,
    uint256 _invocationsAllowance
)
    external
    override
    validAddress(_genericCaller)
    validAddress(_callableContract);
```

**Parameters**

| Name                    | Type      | Description                                                                                                  |
| ----------------------- | --------- | ------------------------------------------------------------------------------------------------------------ |
| `_genericCaller`        | `address` | The address of the generic caller.                                                                           |
| `_callableContract`     | `address` | The address of the contract to be invoked.                                                                   |
| `_invocationsAllowance` | `uint256` | The number of invocations allowed for the specified contract by the generic caller via the holding contract. |

### createHolding

Creates a new holding instance for the specified `user`.

_Clones a new holding contract instance using the reference implementation and associates it with the
`user`'s address and initializes the holding contract._

_Emits an event to signify the creation of the holding contract._

```solidity
function createHolding(address _user) external override onlyRole(STAKING_MANAGER_ROLE) returns (address holding);
```

**Parameters**

| Name    | Type      | Description              |
| ------- | --------- | ------------------------ |
| `_user` | `address` | The address of the user. |

**Returns**

| Name      | Type      | Description                                        |
| --------- | --------- | -------------------------------------------------- |
| `holding` | `address` | The address of the newly created holding contract. |

### unstake

Unstake funds from a the specified Ion Protocol's `_pool` contract for `_holding`.

```solidity
function unstake(
    address _holding,
    address _pool,
    address _to,
    uint256 _amount
)
    external
    override
    onlyRole(STAKING_MANAGER_ROLE);
```

**Parameters**

| Name       | Type      | Description                                     |
| ---------- | --------- | ----------------------------------------------- |
| `_holding` | `address` | address to unstake for.                         |
| `_pool`    | `address` | address of Ion's pool.                          |
| `_to`      | `address` | The address where unstaked tokens will be sent. |
| `_amount`  | `uint256` | The amount of tokens to unstake.                |

### invokeHolding

Allows a generic caller to invoke a function on a contract via a holding contract.
This function performs a generic call on the specified contract address using the provided call data.

Requirements:

- `_holding` must be a valid address representing the holding contract.
- `_contract` must be a valid address representing the target contract.
- The caller must have the `GENERIC_CALLER_ROLE`.
- The allowance for the caller on the specified `_contract` via `_holding` must be greater than 0.

Effects:

- calls `genericCall` on the specified contract address using the provided call data.

```solidity
function invokeHolding(
    address _holding,
    address _contract,
    uint256 _value,
    bytes calldata _call
)
    external
    override
    validAddress(_holding)
    validAddress(_contract)
    onlyRole(GENERIC_CALLER_ROLE)
    nonReentrant
    returns (bool success, bytes memory result);
```

**Parameters**

| Name        | Type      | Description                                                    |
| ----------- | --------- | -------------------------------------------------------------- |
| `_holding`  | `address` | The address of the holding contract where the call is invoked. |
| `_contract` | `address` | The external contract being called by the holding contract.    |
| `_value`    | `uint256` | The amount of Ether to transfer in the call.                   |
| `_call`     | `bytes`   | The call data.                                                 |

**Returns**

| Name      | Type    | Description                                       |
| --------- | ------- | ------------------------------------------------- |
| `success` | `bool`  | Indicates whether the call was successful or not. |
| `result`  | `bytes` | Data obtained from the external call.             |

### setHoldingImplementationReference

Allows the Default Admin to set a new address for `holdingImplementationReference` to be cloned from.

Requirements:

- Caller must have the `DEFAULT_ADMIN_ROLE`.
- `_newReference` should be valid address.

Emits:

- `HoldingImplementationReferenceUpdated` event indicating that holding implementation reference
  has been updated.

```solidity
function setHoldingImplementationReference(address _newReference)
    external
    override
    onlyRole(DEFAULT_ADMIN_ROLE)
    validAddress(_newReference);
```

**Parameters**

| Name            | Type      | Description                                      |
| --------------- | --------- | ------------------------------------------------ |
| `_newReference` | `address` | The address of the new implementation reference. |

### beginDefaultAdminTransfer

Prevents the renouncement of the `DEFAULT_ADMIN_ROLE` by overriding `beginDefaultAdminTransfer` function
of the `AccessControlDefaultAdminRules` extension of the AccessControl.

```solidity
function beginDefaultAdminTransfer(address newAdmin)
    public
    override(AccessControlDefaultAdminRules, IHoldingManager)
    onlyRole(DEFAULT_ADMIN_ROLE);
```

**Parameters**

| Name       | Type      | Description               |
| ---------- | --------- | ------------------------- |
| `newAdmin` | `address` | address of the new admin. |

### getUserHolding

Get the address of the holding associated with the user.

```solidity
function getUserHolding(address _user) external view override returns (address);
```

**Parameters**

| Name    | Type      | Description              |
| ------- | --------- | ------------------------ |
| `_user` | `address` | The address of the user. |

**Returns**

| Name     | Type      | Description          |
| -------- | --------- | -------------------- |
| `<none>` | `address` | the holding address. |

### getInvocationAllowance

Get the allowance for a generic caller to invoke contracts via a holding contract.

```solidity
function getInvocationAllowance(
    address _user,
    address _genericCaller,
    address _callableContract
)
    external
    view
    override
    returns (uint256);
```

**Parameters**

| Name                | Type      | Description                                |
| ------------------- | --------- | ------------------------------------------ |
| `_user`             | `address` | The address of the user.                   |
| `_genericCaller`    | `address` | The address of the generic caller.         |
| `_callableContract` | `address` | The address of the contract to be invoked. |

**Returns**

| Name     | Type      | Description                                                                                                  |
| -------- | --------- | ------------------------------------------------------------------------------------------------------------ |
| `<none>` | `uint256` | The number of invocations allowed for the specified contract by the generic caller via the holding contract. |
