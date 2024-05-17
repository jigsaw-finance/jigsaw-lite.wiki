# JigsawPoints

[Git Source](https://github.com/jigsaw-finance/jigsaw-lite/blob/d950f9a2ed4deba267f52487b6422c2c6422b2a6/src/JigsawPoints.sol)

**Inherits:**
ERC20, ERC20Burnable, AccessControlDefaultAdminRules, ERC20Permit

**Author:**
Hovooo (@hovooo)

Implementation of the Jigsaw Points ERC20 token.

_This contract inherits functionalities from `ERC20`, `ERC20Burnable`, `AccessControlDefaultAdminRules`,
and `ERC20Permit`._

## State Variables

### BURNER_ROLE

Role allowed to perform `burnFrom` operation.

```solidity
bytes32 public constant BURNER_ROLE = keccak256("BURNER_ROLE");
```

## Functions

### validAmount

Modifier to check that the amount is valid (non-zero).

```solidity
modifier validAmount(uint256 _val);
```

**Parameters**

| Name   | Type      | Description          |
| ------ | --------- | -------------------- |
| `_val` | `uint256` | The amount to check. |

### constructor

Constructor that initializes the contract with an `_initialAdmin` and `_premintAmount` amount.

```solidity
constructor(
    address _initialAdmin,
    uint256 _premintAmount
)
    ERC20("Jigsaw Points", "jPoints")
    ERC20Permit("Jigsaw Points")
    AccessControlDefaultAdminRules(2 days, _initialAdmin);
```

**Parameters**

| Name             | Type      | Description                   |
| ---------------- | --------- | ----------------------------- |
| `_initialAdmin`  | `address` | address of the initial admin. |
| `_premintAmount` | `uint256` | amount of tokens to premint.  |

### mint

Creates a `value` amount of tokens and assigns them to `to`, by transferring it from address(0). Relies
on
the `_update` mechanism.

_Emits a `Transfer` event with `from` set to the zero address._

```solidity
function mint(address to, uint256 amount) public onlyRole(DEFAULT_ADMIN_ROLE);
```

### burnFrom

Burns token from an address.

```solidity
function burnFrom(address _user, uint256 _amount) public override onlyRole(BURNER_ROLE) validAmount(_amount);
```

**Parameters**

| Name      | Type      | Description            |
| --------- | --------- | ---------------------- |
| `_user`   | `address` | to burn tokens from.   |
| `_amount` | `uint256` | of tokens to be burnt. |

### beginDefaultAdminTransfer

Prevents the renouncement of the default admin role by overriding `beginDefaultAdminTransfer`.

```solidity
function beginDefaultAdminTransfer(address newAdmin)
    public
    override(AccessControlDefaultAdminRules)
    onlyRole(DEFAULT_ADMIN_ROLE);
```

**Parameters**

| Name       | Type      | Description |
| ---------- | --------- | ----------- |
| `newAdmin` | `address` | address.    |

## Errors

### RenouncingDefaultAdminRoleProhibited

The operation failed because renouncing `DEFAULT_ADMIN_ROLE` is prohibited.

```solidity
error RenouncingDefaultAdminRoleProhibited();
```

### InvalidAmount

The operation failed because amount is zero.

```solidity
error InvalidAmount();
```
