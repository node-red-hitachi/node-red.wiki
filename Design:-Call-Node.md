There are many situations where executing other flow/node in place of a node in a flow is useful similar to procedure call in other programming language.

![call-node-background](images/call-node/call-node-background.png)

The top-left flow and the top-right flow has similar structure - read message, apply some process, then output message.   If we can replace a node execution with other node or flow, we can create reusable flow pattern (template flow).  In this case, the middle flow represents a reusable flow pattern of two flows on the top.   If we can replace execution of *Call#1* with *In#1A* and *Call#2* with *Out#2A*, we can obtain similar flow as top-left one.  Similarly, if we can replace execution of *Call#*1 with *In#1*B and *Call#2* with *Out#2*B, we can obtain similar flow as top-right one.  *Call Node* proposed by this document can support creation of such kind of reusable flows.

# Proposals

This document describes two proposal on this: **call node** and **link-call node**.

## Proposal 1: Call Node

- A node specified by a **Call node** setting panel is invoked in place of the Call node as if the node is placed at the Call node location.  

  ![call-node](images/call-node/call-node.png)

- Number of output port of a call node and its target node must be the same. Otherwise, error is reported.
- Call node specifies single target node in its settings panel.  If calling a flow fragment is needed, the flow must be converted to Subflow.
- Call node has two modes: **Direct** and **Indirect**
  - **Direct mode**
    - Target node is specified directly by call node’s setting
  - **Indirect mode**
    - Specify conditions to select target node from settings panel of Call node. 
      Candidate conditions: direct specification of nodes, topic name matching, belonging tabs, etc.
    - In direct node, node selection operation by users are not needed. 
      Node-RED runtime calculates target nodes of a call node after deply of a flow (or some user operation).
    - Number of target node that is selected at runtime is limited to one.

## Proposal 2: Link-Call Node

- **Link-call** node calls link-in node and returns output message of link-out node from corresponding output port of link-call node. 

  ![link-call-node](images/call-node/link-call-node.png)

- Link-call node specifies relationship between input to link-in, outputs to link-outs in settings panel.

- Any number of nodes can be contained between link-in and link-out nodes.  

- Link-call node can be arbitrary nested.

- In order to process flow of control and flow of messages appropriately, some meta-data must be retained in the flow between link-in and link-out.

