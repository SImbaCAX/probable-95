# probable-95
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

/**
 * @title P2P 能源交易智能合约 (P2P Energy Trading Smart Contract)
 * @dev 结合了防重入攻击 (ReentrancyGuard) 和基于角色的访问控制 (Access Control)
 * 此合约旨在降低传统能源结算中的操作风险，实现即时、透明的点对点交易。
 */

// ==========================================
// 1. 安全组件：防重入锁 (Reentrancy Guard)
// ==========================================
abstract contract ReentrancyGuard {
    uint256 private constant _NOT_ENTERED = 1;
    uint256 private constant _ENTERED = 2;
    uint256 private _status;

    constructor() {
        _status = _NOT_ENTERED;
    }

    // 防止攻击者在函数执行完成前再次调用该函数的修饰器
    modifier nonReentrant() {
        require(_status != _ENTERED, "ReentrancyGuard: 侦测到重入攻击 (reentrant call)");
        _status = _ENTERED;
        _;
        _status = _NOT_ENTERED;
    }
}

// ==========================================
// 2. 核心交易合约 (Core Trading Contract)
// ==========================================
contract EnergyTrading is ReentrancyGuard {
    
    // 管理员（通常为国家电网监管机构或系统所有者）
    address public owner;
    // 预言机地址（智能电表的数据传输节点）
    address public oracle;

    // 能源挂牌信息结构体
    struct EnergyListing {
        uint256 id;             // 挂牌ID
        address payable seller; // 卖方（能源生产者 Prosumer）
        uint256 amountKWh;      // 出售电量 (千瓦时)
        uint256 pricePerKWh;    // 单价 (Wei / 千瓦时)
        bool isActive;          // 是否处于活跃待售状态
    }

    // 交易订单结构体
    struct Order {
        uint256 orderId;
        uint256 listingId;
        address buyer;          // 买方（消费者 Consumer）
        uint256 requestedAmount;// 请求购买的电量
        uint256 lockedFunds;    // 锁定的资金 (Wei)
        bool isSettled;         // 是否已结算（防止重复结算的操作风险）
    }

    uint256 public listingCounter;
    uint256 public orderCounter;

    // 数据存储映射
    mapping(uint256 => EnergyListing) public listings;
    mapping(uint256 => Order) public orders;

    // ==========================================
    // 3. 事件定义 (Events for Transparency)
    // ==========================================
    event EnergyListed(uint256 indexed listingId, address indexed seller, uint256 amount, uint256 price);
    event EnergyOrdered(uint256 indexed orderId, uint256 indexed listingId, address indexed buyer, uint256 amount, uint256 lockedFunds);
    event EnergySettled(uint256 indexed orderId, uint256 finalAmount, uint256 paymentToSeller, uint256 refundToBuyer);
    event OracleUpdated(address oldOracle, address newOracle);

    // ==========================================
    // 4. 访问控制修饰器 (Modifiers)
    // ==========================================
    modifier onlyOwner() {
        require(msg.sender == owner, "Access Denied: 仅限管理员操作");
        _;
    }

    modifier onlyOracle() {
        require(msg.sender == oracle, "Access Denied: 仅限硬件预言机 (智能电表) 触发结算");
        _;
    }

    constructor(address _oracle) {
        owner = msg.sender;
        oracle = _oracle;
    }

    // ==========================================
    // 5. 核心业务逻辑 (Business Logic)
    // ==========================================

    /**
     * @dev 步骤 1：能源生产者 (Prosumer) 挂牌出售多余电量
     * @param _amountKWh 出售电量
     * @param _pricePerKWh 每千瓦时单价
     */
    function listEnergy(uint256 _amountKWh, uint256 _pricePerKWh) external {
        require(_amountKWh > 0, "电量必须大于 0");
        require(_pricePerKWh > 0, "价格必须大于 0");

        listingCounter++;
        listings[listingCounter] = EnergyListing({
            id: listingCounter,
            seller: payable(msg.sender),
            amountKWh: _amountKWh,
            pricePerKWh: _pricePerKWh,
            isActive: true
        });

        emit EnergyListed(listingCounter, msg.sender, _amountKWh, _pricePerKWh);
    }

    /**
     * @dev 步骤 2：消费者 (Consumer) 购买电量并锁定资金 (Escrow)
     * 使用 nonReentrant 规避重入风险，锁定资金以规避违约的操作风险。
     * @param _listingId 挂牌ID
     * @param _amountKWh 欲购买电量
     */
    function buyEnergy(uint256 _listingId, uint256 _amountKWh) external payable nonReentrant {
        EnergyListing storage listing = listings[_listingId];
        
        require(listing.isActive, "该能源挂牌已失效");
        require(_amountKWh > 0 && _amountKWh <= listing.amountKWh, "购买电量超出可用余额");
        
        uint256 requiredFunds = _amountKWh * listing.pricePerKWh;
        require(msg.value >= requiredFunds, "支付的以太币不足以覆盖交易");

        // 扣除库存电量，如果电量卖完则将挂牌设为不活跃
        listing.amountKWh -= _amountKWh;
        if (listing.amountKWh == 0) {
            listing.isActive = false;
        }

        orderCounter++;
        orders[orderCounter] = Order({
            orderId: orderCounter,
            listingId: _listingId,
            buyer: msg.sender,
            requestedAmount: _amountKWh,
            lockedFunds: requiredFunds,
            isSettled: false
        });

        // 找零（如果买方发送了多余的 ETH）
        uint256 refund = msg.value - requiredFunds;
        if (refund > 0) {
            payable(msg.sender).transfer(refund);
        }

        emit EnergyOrdered(orderCounter, _listingId, msg.sender, _amountKWh, requiredFunds);
    }

    /**
     * @dev 步骤 3：预言机确认物理交割并自动结算 (Automated Settlement)
     * 由智能电表 (Oracle) 确认电量传输完毕后调用，彻底消除人工结算带来的操作风险和延迟。
     * @param _orderId 订单ID
     * @param _actualDeliveredKWh 实际传输成功的电量
     */
    function settleTransaction(uint256 _orderId, uint256 _actualDeliveredKWh) external onlyOracle nonReentrant {
        Order storage order = orders[_orderId];
        require(!order.isSettled, "该订单已结算，防止重复支付");
        require(_actualDeliveredKWh <= order.requestedAmount, "实际交割量不能大于请求量");

        order.isSettled = true;
        EnergyListing memory listing = listings[order.listingId];

        // 计算应付给卖方的资金
        uint256 paymentToSeller = _actualDeliveredKWh * listing.pricePerKWh;
        // 计算由于损耗或未完全交割，需要退还给买方的资金
        uint256 refundToBuyer = order.lockedFunds - paymentToSeller;

        // 资金清算 (Clearing)
        if (paymentToSeller > 0) {
            listing.seller.transfer(paymentToSeller);
        }
        if (refundToBuyer > 0) {
            payable(order.buyer).transfer(refundToBuyer);
        }

        emit EnergySettled(_orderId, _actualDeliveredKWh, paymentToSeller, refundToBuyer);
    }

    // ==========================================
    // 6. 系统管理
    // ==========================================
    
    // 允许管理员更新预言机地址（防止旧设备损坏等操作风险）
    function setOracle(address _newOracle) external onlyOwner {
        require(_newOracle != address(0), "预言机地址不能为零");
        emit OracleUpdated(oracle, _newOracle);
        oracle = _newOracle;
    }
}
