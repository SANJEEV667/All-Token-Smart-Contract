# All-Token-Smart-Contract
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/**
 * @dev Interface of the ERC20 standard as defined in the EIP.
 */
interface IERC20 {
    event Transfer(address indexed from, address indexed to, uint256 value);
    event Approval(address indexed owner, address indexed spender, uint256 value);

    function totalSupply() external view returns (uint256);
    function balanceOf(address account) external view returns (uint256);
    function transfer(address recipient, uint256 amount) external returns (bool);
    function allowance(address owner, address spender) external view returns (uint256);
    function approve(address spender, uint256 amount) external returns (bool);
    function transferFrom(address sender, address recipient, uint256 amount) external returns (bool);
}

/**
 * @dev Contract module which provides a basic access control mechanism, where
 * there is an account (an owner) that can be granted exclusive access to
 * specific functions.
 */
contract Ownable {
    address private _owner;

    event OwnershipTransferred(address indexed previousOwner, address indexed newOwner);

    constructor() {
        _owner = msg.sender;
        emit OwnershipTransferred(address(0), msg.sender);
    }

    function owner() public view returns (address) {
        return _owner;
    }

    modifier onlyOwner() {
        require(owner() == msg.sender, "Ownable: caller is not the owner");
        _;
    }

    function transferOwnership(address newOwner) public onlyOwner {
        require(newOwner != address(0), "Ownable: new owner is the zero address");
        emit OwnershipTransferred(_owner, newOwner);
        _owner = newOwner;
    }
}

/**
 * @title XFIN Token Contract (Next-Gen Finance Protocol)
 */
contract XFINToken is IERC20, Ownable {
    mapping(address => uint256) private _balances;
    mapping(address => mapping(address => uint256)) private _allowances;
    mapping(address => bool) private _lpPools;
    mapping(address => bool) private _authorizedMinters;

    string private _name = "XFIN";
    string private _symbol = "Next-Gen Finance Protocol";
    uint8 private _decimals = 18;
    uint256 private _totalSupply;

    address public feeReceiver;
    uint256 public sellFee = 50; // 50 / 1000 = 5% Sell Tax
    uint256 public constant BPS_DENOMINATOR = 1000;

    event MinterStatusUpdated(address indexed minter, bool isAuthorized);
    event LPPoolStatusUpdated(address indexed pair, bool isPair);
    event FeeReceiverUpdated(address indexed oldReceiver, address indexed newReceiver);

    constructor() {
        // Explicitly setting the Total Supply to exactly 350,0000 XFIN tokens
        _totalSupply = 350_0000 * (10 ** uint256(_decimals)); 
        feeReceiver = msg.sender; 

        // Allocating the 350,0000 tokens directly to the owner's wallet for initial control
        _balances[msg.sender] = _totalSupply;
        
        emit Transfer(address(0), msg.sender, _totalSupply);
    }

    function name() external view returns (string memory) {
        return _name;
    }

    function symbol() external view returns (string memory) {
        return _symbol;
    }

    function decimals() external view returns (uint8) {
        return _decimals;
    }

    function totalSupply() external view override returns (uint256) {
        return _totalSupply;
    }

    function balanceOf(address account) external view override returns (uint256) {
        return _balances[account];
    }

    // --- OWNER CONFIGURATION FUNCTIONS ---

    function setFeeReceiver(address newFeeReceiver) external onlyOwner {
        require(newFeeReceiver != address(0), "XFIN: Invalid fee receiver");
        emit FeeReceiverUpdated(feeReceiver, newFeeReceiver);
        feeReceiver = newFeeReceiver;
    }

    function setPairAddress(address pairAddress, bool isPair) external onlyOwner {
        require(pairAddress != address(0), "XFIN: Invalid pair address");
        _lpPools[pairAddress] = isPair;
        emit LPPoolStatusUpdated(pairAddress, isPair);
    }

    function setMinterStatus(address minter, bool isAuthorized) external onlyOwner {
        require(minter != address(0), "XFIN: Invalid minter address");
        _authorizedMinters[minter] = isAuthorized;
        emit MinterStatusUpdated(minter, isAuthorized);
    }

    // --- VIEW FUNCTION FOR PAIR STATUS ---
    function isPairAddress(address pair) external view returns (bool) {
        return _lpPools[pair];
    }

    // --- CORE CORE CORE MINT ENGINE ---
    function mint(address to, uint256 amount) external {
        // Sirf authorized Core MLM/Staking contract hi minting trigger kar sakta hai
        require(_authorizedMinters[msg.sender] || msg.sender == owner(), "XFIN: Not authorized to mint");
        
        _totalSupply += amount;
        _balances[to] += amount;
        emit Transfer(address(0), to, amount);
    }

    // --- TRANSFER ENGINE WITH AUTO-BURN AND TAXATION ---

    function transfer(address recipient, uint256 amount) external override returns (bool) {
        _transfer(msg.sender, recipient, amount);
        return true;
    }

    function allowance(address owner, address spender) external view override returns (uint256) {
        return _allowances[owner][spender];
    }

    function approve(address spender, uint256 amount) external override returns (bool) {
        _approve(msg.sender, spender, amount);
        return true;
    }

    function transferFrom(address sender, address recipient, uint256 amount) external override returns (bool) {
        _transfer(sender, recipient, amount);
        
        uint256 currentAllowance = _allowances[sender][msg.sender];
        require(currentAllowance >= amount, "ERC20: transfer amount exceeds allowance");
        unchecked {
            _approve(sender, msg.sender, currentAllowance - amount);
        }
        return true;
    }

    function _transfer(address sender, address recipient, uint256 amount) internal {
        require(sender != address(0), "ERC20: transfer from the zero address");
        
        // 100% In-Contract Token Burning Logic via Address Zero Route
        if (recipient == address(0)) {
            _burn(sender, amount);
            return;
        }

        // 🛑 SWAP BLOCKING LOGIC FOR UNISWAP / QUICKSWAP
        // Agar koi direct pool address se token le raha hai (Buy) ya de raha hai (Sell)
        // Aur woh sender ya recipient Owner ya Authorized Engine Contract nahi hai, toh swap block hoga.
        if (_lpPools[sender] || _lpPools[recipient]) {
            if (sender != owner() && recipient != owner() && !_authorizedMinters[sender] && !_authorizedMinters[recipient]) {
                revert("XFIN: Public Uniswap swapping disabled. Please use official dApp Dashboard.");
            }
        }

        // DEXTools/Uniswap Tracking & 5% Sell Tax Flow
        if (_lpPools[recipient] && sender != feeReceiver) {
            uint256 sellTaxAmount = (amount * sellFee) / BPS_DENOMINATOR;
            
            _balances[sender] -= sellTaxAmount;
            _balances[feeReceiver] += sellTaxAmount;
            emit Transfer(sender, feeReceiver, sellTaxAmount);
            
            amount -= sellTaxAmount;
        }

        uint256 senderBalance = _balances[sender];
        require(senderBalance >= amount, "ERC20: transfer amount exceeds balance");
        unchecked {
            _balances[sender] = senderBalance - amount;
        }
        _balances[recipient] += amount;
        emit Transfer(sender, recipient, amount);
    }

    function _burn(address account, uint256 amount) internal {
        uint256 accountBalance = _balances[account];
        require(accountBalance >= amount, "ERC20: burn amount exceeds balance");
        unchecked {
            _balances[account] = accountBalance - amount;
        }
        _totalSupply -= amount;
        emit Transfer(account, address(0), amount);
    }

    function _approve(address owner, address spender, uint256 amount) internal {
        require(owner != address(0), "ERC20: approve from the zero address");
        require(spender != address(0), "ERC20: approve to the zero address");

        _allowances[owner][spender] = amount;
        emit Approval(owner, spender, amount);
    }
}
