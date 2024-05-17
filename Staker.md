# Staker

[Git Source](https://github.com/jigsaw-finance/jigsaw-lite/blob/d950f9a2ed4deba267f52487b6422c2c6422b2a6/src/Staker.sol)

**Author:**
Hovooo (@hovooo)

Staker is a contract responsible for distributing rewards in the form of jPoints to early users
of the Jigsaw protocol.

This contract accepts wstETH tokens as `tokenIn` and distributes rewards in jPoints accordingly.

It is not intended for direct use; interaction should be done through the `stakingManager` contract.

_This contract inherits functionalities from `Ownable2Step`, `Pausable`, and `ReentrancyGuard`._

## State Variables

### tokenIn

Address of the staking token.

```solidity
address public immutable override tokenIn;
```

### rewardToken

Address of the reward token.

```solidity
address public immutable override rewardToken;
```

### stakingManager

Address of the staking manager.

```solidity
address public immutable override stakingManager;
```

### periodFinish

Timestamp indicating when the current reward distribution ends.

```solidity
uint256 public override periodFinish = 0;
```

### rewardRate

Rate of rewards per second.

```solidity
uint256 public override rewardRate = 0;
```

### rewardsDuration

Duration of current reward period.

```solidity
uint256 public override rewardsDuration;
```

### lastUpdateTime

Timestamp of the last update time.

```solidity
uint256 public override lastUpdateTime;
```

### rewardPerTokenStored

Stored rewards per token.

```solidity
uint256 public override rewardPerTokenStored;
```

### userRewardPerTokenPaid

Mapping of user addresses to the amount of rewards already paid to them.

```solidity
mapping(address => uint256) public override userRewardPerTokenPaid;
```

### rewards

Mapping of user addresses to their accrued rewards.

```solidity
mapping(address => uint256) public override rewards;
```

### totalSupplyLimit

Total supply limit of the staking token.

```solidity
uint256 public constant totalSupplyLimit = 1e34;
```

### \_totalSupply

```solidity
uint256 private _totalSupply;
```

### \_balances

```solidity
mapping(address => uint256) private _balances;
```

## Functions

### updateReward

Modifier to update the reward for a specified account.

```solidity
modifier updateReward(address account);
```

**Parameters**

| Name      | Type      | Description                                           |
| --------- | --------- | ----------------------------------------------------- |
| `account` | `address` | The account for which the reward needs to be updated. |

### validAddress

Modifier to check if the provided address is valid.

```solidity
modifier validAddress(address _address);
```

**Parameters**

| Name       | Type      | Description                 |
| ---------- | --------- | --------------------------- |
| `_address` | `address` | to be checked for validity. |

### validAmount

Modifier to check if the provided amount is valid.

```solidity
modifier validAmount(uint256 _amount);
```

**Parameters**

| Name      | Type      | Description                 |
| --------- | --------- | --------------------------- |
| `_amount` | `uint256` | to be checked for validity. |

### onlyStakingManager

Modifier to restrict a function to be called only by the staking manager.

Reverts the transaction if the caller is not the staking manager.

```solidity
modifier onlyStakingManager();
```

### constructor

Constructor function for initializing the Staker contract.

```solidity
constructor(
    address _initialOwner,
    address _tokenIn,
    address _rewardToken,
    address _stakingManager,
    uint256 _rewardsDuration
)
    Ownable(_initialOwner)
    validAddress(_tokenIn)
    validAddress(_rewardToken)
    validAddress(_stakingManager)
    validAmount(_rewardsDuration);
```

**Parameters**

| Name               | Type      | Description                                    |
| ------------------ | --------- | ---------------------------------------------- |
| `_initialOwner`    | `address` | The initial owner of the contract              |
| `_tokenIn`         | `address` | The address of the token to be staked          |
| `_rewardToken`     | `address` | The address of the reward token                |
| `_stakingManager`  | `address` | The address of the staking manager contract    |
| `_rewardsDuration` | `uint256` | The duration of the rewards period, in seconds |

### deposit

Performs a deposit operation for `_user`.

_Updates participants' rewards._

```solidity
function deposit(
    address _user,
    uint256 _amount
)
    external
    override
    onlyStakingManager
    whenNotPaused
    nonReentrant
    updateReward(_user)
    validAmount(_amount);
```

**Parameters**

| Name      | Type      | Description     |
| --------- | --------- | --------------- |
| `_user`   | `address` | to deposit for. |
| `_amount` | `uint256` | to deposit.     |

### exit

Withdraws specified `_amount` and claims rewards for the `_user`.

_This function enables the caller to exit the investment and claim their rewards._

```solidity
function exit(address _user, address _to) external override onlyStakingManager;
```

**Parameters**

| Name    | Type      | Description                          |
| ------- | --------- | ------------------------------------ |
| `_user` | `address` | to withdraw and claim for.           |
| `_to`   | `address` | address to which funds will be sent. |

### withdraw

Withdraws investment from staking.

_Updates participants' rewards._

```solidity
function withdraw(
    address _user,
    uint256 _amount
)
    internal
    whenNotPaused
    nonReentrant
    updateReward(_user)
    validAmount(_amount);
```

**Parameters**

| Name      | Type      | Description      |
| --------- | --------- | ---------------- |
| `_user`   | `address` | to withdraw for. |
| `_amount` | `uint256` | to withdraw.     |

### claimRewards

Claims the rewards for the caller.

_This function allows the caller to claim their earned rewards._

```solidity
function claimRewards(address _user, address _to) internal nonReentrant updateReward(_user);
```

**Parameters**

| Name    | Type      | Description                            |
| ------- | --------- | -------------------------------------- |
| `_user` | `address` | to claim rewards for.                  |
| `_to`   | `address` | address to which rewards will be sent. |

### setRewardsDuration

Sets the duration of each reward period.

```solidity
function setRewardsDuration(uint256 _rewardsDuration) external override onlyOwner;
```

**Parameters**

| Name               | Type      | Description               |
| ------------------ | --------- | ------------------------- |
| `_rewardsDuration` | `uint256` | The new rewards duration. |

### addRewards

Adds more rewards to the contract.

_Prior approval is required for this contract to transfer rewards from `_from` address._

```solidity
function addRewards(
    address _from,
    uint256 _amount
)
    external
    override
    onlyOwner
    validAmount(_amount)
    updateReward(address(0));
```

**Parameters**

| Name      | Type      | Description                       |
| --------- | --------- | --------------------------------- |
| `_from`   | `address` | address to transfer rewards from. |
| `_amount` | `uint256` | The amount of new rewards.        |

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
function renounceOwnership() public pure override;
```

### totalSupply

Returns the total supply of the staking token.

```solidity
function totalSupply() external view override returns (uint256);
```

### balanceOf

Returns the total invested amount for an account.

```solidity
function balanceOf(address _account) external view override returns (uint256);
```

**Parameters**

| Name       | Type      | Description                |
| ---------- | --------- | -------------------------- |
| `_account` | `address` | The participant's address. |

### lastTimeRewardApplicable

Returns the last time rewards were applicable.

```solidity
function lastTimeRewardApplicable() public view override returns (uint256);
```

### rewardPerToken

Returns rewards per token.

```solidity
function rewardPerToken() public view override returns (uint256);
```

### earned

Returns accrued rewards for an account.

```solidity
function earned(address _account) public view override returns (uint256);
```

**Parameters**

| Name       | Type      | Description                |
| ---------- | --------- | -------------------------- |
| `_account` | `address` | The participant's address. |

### getRewardForDuration

Returns the reward amount for a specific time range.

```solidity
function getRewardForDuration() external view override returns (uint256);
```
