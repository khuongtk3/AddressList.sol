# AddressList.sol
Contract deployed via Web3 AddressList.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract AddressList {
    address[] public users;

    function addUser(address _user) public {
        users.push(_user);
    }

    function getCount() public view returns (uint) {
        return users.length;
    }
}
