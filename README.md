# SimpleVote.sol
How to deploy a contract on Base Chain
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SimpleVote {
    uint public yes;
    uint public no;

    function voteYes() public {
        yes++;
    }

    function voteNo() public {
        no++;
    }
}
