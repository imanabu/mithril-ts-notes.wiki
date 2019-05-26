Use the following formula,

* Put ts-loader and ts-node in you dev dependencies
* Also add mocha, node, assert and supertest (handy for REST API test designs) @types in your dev dependencies
* The script.test looks like below. I write all the test under test folder and always name then as something.test.ts. Actually I name then in number sequence like 100.db.spec.ts, 200.api.spec.ts etc so that 
I can run tests effortlessly in sequence. But having ts-nodes/register will let you test and debug with generated
typescript source maps.

      {
      "scripts": {
        "test": "mocha -exit -r ts-node/register test/**/*.spec.ts",
      },
      "devDependencies": {
        "@types/assert": "^1.4.2",
        "@types/express": "^4.16.1",
        "@types/mocha": "^5.2.6",
        "@types/node": "^11.13.4",
        "@types/supertest": "^2.0.7",
        "express": "^4.16.4",
        "mocha": "^6.1.2",
        "should": "^13.2.3",
        "superagent": "^5.0.2",
        "supertest": "^4.0.2",
        "ts-loader": "^5.3.3",
        "ts-node": "^8.0.3",
        "typescript": "^3.4.5"
      }
    }
