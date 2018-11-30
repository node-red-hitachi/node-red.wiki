_**This is a work in progress.**_

# Description
## Test target
Node-RED project already provides the tools for testing:
- Runtime
- [Node](https://github.com/node-red/node-red-node-test-helper)
- Editor (under development)

This design note focuses on realizing flow testing.

## Requirements
Basic requirements of this tool are as follows.
- Node-RED user can test flows without programming.
- Node-RED uesr can see the test results on the editor.
- The original flow should be tested.  If the testing target is a copied flow, sync problem will happen.

## Usecase
1. Node-RED user does regression testing for the existing flows when updating Node-RED or services that connect with Node-RED.
1. Node-RED automatically runs a test on Travis CI when pull request was posted.


# Development
## Test node
There are two new nodes called test-in node and test-out node.  Test-in node sends a mock message on behalf of the actual input node such as http-in node, and test-out node receives a message on behalf of the actual output node such as http-response node.

### test-in node

### test-out node

## Sidebar
User can do the following actions on test sidebar.
- Choose test cases to run.
- Click `Run` button to start testing.
- See the result of each test case.

![Sidebar of flow testing](https://raw.githubusercontent.com/wiki/node-red-hitachi/node-red/images/flow_testing/flowtesting_sidebar.png)