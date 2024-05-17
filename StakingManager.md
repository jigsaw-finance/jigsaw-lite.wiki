# StakingManager

[Git Source](https://github.com/jigsaw-finance/jigsaw-lite/blob/d950f9a2ed4deba267f52487b6422c2c6422b2a6/src/StakingManager.sol)

**Author:**
Hovooo (@hovooo)

Manages the distribution of rewards to early users of Jigsaw by facilitating staking of underlying assets.

Staked assets are deposited into Ion's `Pool` Contract to generate yield and earn jPoints, redeemable for
governance $JIG tokens.

For more information on Ion Protocol, visit https://ionprotocol.io.

_This contract inherits functionalities from `Pausable`, `ReentrancyGuard`, and `Ownable2Step`._

## State Variables

### holdingManager

Address of the Holding Manager contract.

_The Holding Manager is responsible for creating and managing user Holdings._

```solidity
IHoldingManager public immutable override holdingManager;
```

### underlyingAsset

Address of the underlying asset used for staking.

```solidity
address public immutable override underlyingAsset;
```

### rewardToken

Address of the reward token distributed for staking.

```solidity
address public immutable override rewardToken;
```

### ionPool

Address of the Ion Pool contract.

```solidity
address public immutable override ionPool;
```

### staker

Address of the Staker contract used for jPoints distribution.

```solidity
address public immutable override staker;
```

### lockupExpirationDate

Represents the expiration date for the staking lockup period.
After this date, staked funds can be withdrawn.

_If not withdrawn will continue to generate rewards in `underlyingAsset` and,
if applicable, additional jPoints as long as staked._

```solidity
uint256 public override lockupExpirationDate;
```

## Functions

### validAmount

Modifier to check if the provided amount is valid.

```solidity
modifier validAmount(uint256 _amount);
```

**Parameters**

| Name      | Type      | Description                 |
| --------- | --------- | --------------------------- |
| `_amount` | `uint256` | to be checked for validity. |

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

Constructor function for initializing the StakerManager contract.

```solidity
constructor(
    address _initialOwner,
    address _holdingManager,
    address _underlyingAsset,
    address _rewardToken,
    address _ionPool,
    uint256 _rewardsDuration
)
    Ownable(_initialOwner)
    validAddress(_holdingManager)
    validAddress(_underlyingAsset)
    validAddress(_rewardToken)
    validAddress(_ionPool)
    validAmount(_rewardsDuration);
```

**Parameters**

| Name               | Type      | Description                                       |
| ------------------ | --------- | ------------------------------------------------- |
| `_initialOwner`    | `address` | Address of the initial owner.                     |
| `_holdingManager`  | `address` | Address of the holding manager contract.          |
| `_underlyingAsset` | `address` | Address of the underlying asset used for staking. |
| `_rewardToken`     | `address` | Address of the reward token.                      |
| `_ionPool`         | `address` | Address of the IonPool Contract.                  |
| `_rewardsDuration` | `uint256` | Duration of the rewards period.                   |

### stake

Stakes a specified amount of assets for the msg.sender.

Requirements:

- The caller must have sufficient assets to stake.
- The Ion `Pool` Contract's supply cap should not exceed its limit after the user's stake operation.
- Prior approval is required for this contract to transfer assets on behalf of the user.

Effects:

- If the user does not have an existing holding, a new holding is created for the user.
- Supplies the specified amount of underlying asset to the Ion's `Pool` Contract to earn interest.
- Tracks the deposit in the `Staker` Contract to earn jPoints for staking.

Emits:

- `Staked` event indicating the staking action.

_Initiates the staking operation by transferring the specified `_amount` from the user's wallet to the
contract, while simultaneously recording this deposit within the Jigsaw `Staker` Contract._

```solidity
function stake(uint256 _amount) external override nonReentrant whenNotPaused validAmount(_amount);
```

**Parameters**

| Name      | Type      | Description         |
| --------- | --------- | ------------------- |
| `_amount` | `uint256` | of assets to stake. |

### unstake

Performs unstake operation.

Requirements:

- The `lockupExpirationDate` should have already expired.
- The caller must possess sufficient staked assets to fulfill the withdrawal.
- The `_to` address must be a valid Ethereum address.

Effects:

- Unstakes deposited and accrued underlying assets from Ion's `Pool` Contract.
- Withdraws jPoint rewards from `Staker` Contract.
- Withdraws Ion rewards from `Holding` through `HoldingManager` Contract.

Emits:

- `Unstaked` event indicating the unstaking action.

_Initiates the withdrawal of staked assets by transferring all the deposited assets plus generated yield from
the Ion's `Pool` Contract and earned jPoint rewards from `Staker` Contract to the designated recipient `_to`._

```solidity
function unstake(address _to) external override nonReentrant whenNotPaused validAddress(_to);
```

**Parameters**

| Name  | Type      | Description                             |
| ----- | --------- | --------------------------------------- |
| `_to` | `address` | address to receive the unstaked assets. |

### pause

Triggers stopped state.

```solidity
function pause() external override onlyOwner whenNotPaused;
```

### unpause

Returns to normal state.

```solidity
function unpause() external override onlyOwner whenPaused;
```

### renounceOwnership

Renounce ownership override to prevent accidental loss of contract ownership.

_This function ensures that the contract's ownership cannot be lost unintentionally._

```solidity
function renounceOwnership() public pure override(IStakingManager, Ownable);
```

### setLockupExpirationDate

Allows the default admin role to set a new lockup expiration date.

Requirements:

- Caller must be `Owner`.
- `_newDate` should be different from `lockupExpirationDate`.

Effects:

- Sets `lockupExpirationDate` to `_newDate`.

Emits:

- `LockupExpirationDateUpdated` event indicating that lockup expiration date has been updated.

```solidity
function setLockupExpirationDate(uint256 _newDate) external onlyOwner;
```

**Parameters**

| Name       | Type      | Description                               |
| ---------- | --------- | ----------------------------------------- |
| `_newDate` | `uint256` | The new lockup expiration date to be set. |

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
