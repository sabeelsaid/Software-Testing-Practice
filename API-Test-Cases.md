# API Testing Practice

## API Test Cases

### API-TC-01: Get Post 1
Endpoint: /posts/1
Excepted Result: Post ID should be 1.
Actual Result: ID is 1.
Status: Pass

### API-TC-02: Get Post 2
Endpoint: /posts/2
Excepted Result: Post ID should be 2.
Actual Result: ID is 2.
Status: Pass

### API-TC-03: Get Post 3
Endpoint: /posts/3
Excepted Result: Post ID should be 3.
Actual Result: ID is 3.
Status: Pass

### API-TC-04: Get Invalid Post ID
Endpoint: /posts/999
Excepted Result: Post ID should be not found.
Actual Result:HTTP 404 not found.
Status: Pass

### API-TC-01: Get Invalid Post ID
Endpoint: /posts/999
Excepted Result:No Posts data should be returned.
Actual Result:Blank Responce.
Status: Pass
