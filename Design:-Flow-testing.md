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

## Sidebar
User can do the following actions on test sidebar.
- Choose test cases to run.
- Click `Run` button to start testing.
- See the result of each test case.

