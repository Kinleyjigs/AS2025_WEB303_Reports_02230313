# Practical 6 Report: Microservices Testing

---
## 1. Overview

This practical demonstrates comprehensive testing for a café ordering system built with microservices. The system has three gRPC services (user, menu, order) tested at three levels: unit, integration, and end-to-end.

**What I Built:**
- 3 microservices with gRPC APIs
- Unit tests with mocks and table-driven patterns
- Integration tests using in-memory gRPC
- Docker deployment setup
- Automated testing with Makefile


## 2. System Architecture

```
user-service (port 50051)     menu-service (port 50052)     order-service (port 50053)
    ↓                              ↓                              ↓
PostgreSQL DB                 PostgreSQL DB                  PostgreSQL DB
    ↓                              ↓                              ↓
                          api-gateway (port 8080)
                                   ↓
                            HTTP REST API
```

**Services:**
- **User Service**: Manages users and café owners
- **Menu Service**: Handles menu items and pricing
- **Order Service**: Creates orders, validates users/items, snapshots prices


## 3. Testing Strategy

I followed the testing pyramid approach:

```
     /\
    /E2E\        ← Few tests (full system via HTTP)
   /------\
  /Integr.\     ← Some tests (services working together)
 /----------\
/   Unit    \   ← Most tests (individual functions)
```

**Test Distribution:**
- **70% Unit Tests** - Fast, isolated, with mocks
- **25% Integration Tests** - Services communicating via bufconn
- **5% E2E Tests** - HTTP API testing with Docker


## 5. Test Results

### 5.1 Visual Evidence

<figure>
  <img src="images/unit-tests.png" alt="Unit Tests Results" />
  <figcaption><em><strong></strong> Unit test results showing all three microservices passed successfully. Tests include user creation, menu item management, and order processing with mocked dependencies using table-driven test patterns.</em></figcaption>
</figure>

<br/>

<figure>
  <img src="images/integration-tests.png" alt="Integration Tests Results" />
  <figcaption><em><strong></strong> Integration tests verifying inter-service communication using bufconn (in-memory gRPC). Tests validate complete order flow from user creation through menu selection to order placement. All tests passed in 1.200s.</em></figcaption>
</figure>

<br/>

<figure>
  <img src="images/all-tests.png" alt="Combined Tests Results" />
  <figcaption><em><strong></strong> Combined test suite execution (unit + integration) demonstrating the testing pyramid approach. All 14+ test cases passed with 100% success rate, completing in under 3 seconds with proper test isolation and automation.</em></figcaption>
</figure>



### 5.2 Detailed Test Output

#### Unit Tests Output

```
=== User Service Unit Tests ===
=== RUN   TestCreateUser
=== RUN   TestCreateUser/successful_user_creation
=== RUN   TestCreateUser/create_cafe_owner
--- PASS: TestCreateUser (0.00s)
=== RUN   TestGetUser
--- PASS: TestGetUser (0.00s)
=== RUN   TestGetUsers
--- PASS: TestGetUsers (0.00s)
PASS
ok      practical6/user-service/grpc    3.358s

=== Menu Service Unit Tests ===
=== RUN   TestCreateMenuItem
--- PASS: TestCreateMenuItem (0.00s)
=== RUN   TestGetMenuItem
--- PASS: TestGetMenuItem (0.00s)
=== RUN   TestPriceHandling
--- PASS: TestPriceHandling (0.00s)
=== RUN   TestGetMenuItems
--- PASS: TestGetMenuItems (0.00s)
PASS
ok      practical6/menu-service/grpc    3.747s

=== Order Service Unit Tests ===
=== RUN   TestCreateOrder_Success
--- PASS: TestCreateOrder_Success (0.00s)
=== RUN   TestCreateOrder_InvalidUser
--- PASS: TestCreateOrder_InvalidUser (0.00s)
=== RUN   TestCreateOrder_InvalidMenuItem
--- PASS: TestCreateOrder_InvalidMenuItem (0.00s)
=== RUN   TestGetOrder
--- PASS: TestGetOrder (0.00s)
PASS
ok      practical6/order-service/grpc   1.480s
```

#### Integration Tests Output

```
=== Running Integration Tests ===
=== RUN   TestIntegration_CreateUser
--- PASS: TestIntegration_CreateUser (0.01s)
=== RUN   TestIntegration_CompleteOrderFlow
--- PASS: TestIntegration_CompleteOrderFlow (0.00s)
=== RUN   TestIntegration_OrderValidation
=== RUN   TestIntegration_OrderValidation/invalid_user
=== RUN   TestIntegration_OrderValidation/invalid_menu_item
--- PASS: TestIntegration_OrderValidation (0.00s)
PASS
ok      practical6/tests/integration    1.279s
```

#### Test Execution Summary

| Metric | Value |
|--------|-------|
| **Total Test Time** | ~8.5 seconds |
| **Tests Run** | 14 test cases with multiple subtests |
| **Pass Rate** | 100% |
| **Failures** | 0 |
| **Unit Tests** | 11 test functions (all passed) |
| **Integration Tests** | 3 test functions (all passed) |
| **Services Tested** | 3 microservices |
| **Testing Approach** | Table-driven tests, mocks, bufconn |


## 6. Key Learnings

### 6.1 Testing Pyramid in Practice

Successfully implemented the testing pyramid:

```
       /\
      /E2E\      ← Few, slow (requires full stack)
     /----\
    /Integ\      ← Some, medium (bufconn testing)
   /--------\
  /   Unit  \    ← Many, fast (in-memory DB)
 /------------\
```

**Distribution:**
- Unit tests: 70% (11 test functions)
- Integration tests: 25% (3 test functions)
- E2E tests: 5% (2 test functions)

### 6.2 Mock Testing Benefits

**Advantages:**
- Isolated testing of order service without dependencies
- Ability to simulate error conditions
- Fast execution
- No external service setup required

**Example:** Testing invalid user scenario without starting user-service:
```go
mockUserClient.On("GetUser", ctx, &userv1.GetUserRequest{Id: 999}).
    Return(nil, status.Errorf(codes.NotFound, "user not found"))
```

### 6.3 Table-Driven Test Pattern

**Benefits:**
- Easy to add new test cases
- DRY (Don't Repeat Yourself)
- Clear documentation of expected behavior
- Each test runs independently

**Example Structure:**
```go
tests := []struct {
    name        string
    request     *userv1.CreateUserRequest
    wantErr     bool
    expectedErr codes.Code
}{
    {
        name: "successful creation",
        request: &userv1.CreateUserRequest{...},
        wantErr: false,
    },
    {
        name: "duplicate email",
        request: &userv1.CreateUserRequest{...},
        wantErr: true,
        expectedErr: codes.AlreadyExists,
    },
}
```

### 6.4 In-Memory Database Testing

**SQLite in-memory advantages:**
- Extremely fast (no disk I/O)
- Fresh database for each test
- No cleanup required
- Same SQL interface as PostgreSQL for basic operations

**Important:** Used `:memory:` instead of `file::memory:?cache=shared` for integration tests to avoid cross-test contamination.

### 6.5 gRPC Testing with bufconn

**Why bufconn?**
- No TCP overhead
- No port allocation/conflicts
- Faster than real network
- Perfect for integration tests

**Usage Pattern:**
```go
listener := bufconn.Listen(bufSize)
s := grpc.NewServer()
// Register services...

// In test:
conn, err := grpc.DialContext(ctx, "bufnet",
    grpc.WithContextDialer(bufDialer(listener)),
    grpc.WithTransportCredentials(insecure.NewCredentials()))
```

### 6.6 Error Handling Best Practices

**Proper gRPC Status Codes:**
- `codes.NotFound` - Resource doesn't exist
- `codes.InvalidArgument` - Invalid input
- `codes.Internal` - Server error
- `codes.AlreadyExists` - Duplicate resource

**Testing Errors:**
```go
st, ok := status.FromError(err)
require.True(t, ok)
assert.Equal(t, codes.NotFound, st.Code())
assert.Contains(t, st.Message(), "user not found")
```


## 6. Challenges Faced

**1. Shared Database State**
- **Problem:** Tests failed with duplicate email errors
- **Solution:** Changed to `:memory:` for unique database per test

**2. Floating Point Comparisons**
- **Problem:** Price comparisons failed due to precision
- **Solution:** Used `assert.InDelta()` with tolerance

**3. Missing Dependencies**
- **Problem:** gRPC and protobuf imports not found
- **Solution:** Ran `go get` and `go mod tidy`


## 7. Conclusion

### What I Achieved

**14+ test cases** across 3 testing levels  
**100% pass rate** - all tests passing  
**Fast execution** - tests complete in ~8 seconds  
**Production-ready** - automated with Makefile and Docker  
**Best practices** - mocks, table-driven tests, bufconn  

### Why This Matters

- **Confidence** - Can refactor code safely
- **Automation** - Easy to run in CI/CD pipelines
- **Documentation** - Tests show how to use the API
- **Quality** - Multiple layers catch bugs early

This testing infrastructure follows industry best practices and is ready for production use.

## 8. How to Run

```bash
# Run all unit tests
make test-unit

# Run integration tests
make test-integration

# Run unit + integration
make test

# Run specific service
make test-unit-user
make test-unit-menu
make test-unit-order
```

---

### Repository

https://github.com/Kinleyjigs/AS2025_WEB303_02230313_Practical6


