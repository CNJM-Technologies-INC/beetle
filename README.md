# Beetle Programming Language

**The full-stack language that bridges performance and productivity**


---

## What is Beetle?

Beetle (`.btl`) is a modern, high-performance programming language designed to eliminate the need for multiple languages in your technology stack. It combines the ergonomics of Python, the power of C++, the speed of Fortran, and the financial precision of COBOL into one cohesive language.

### Key Design Goals

- **Full-stack development** in a single language
- **Financial correctness** with exact decimal arithmetic
- **Systems-level control** with safe defaults
- **High performance** through LLVM native compilation
- **Developer productivity** with modern language features

---

## Why Choose Beetle?

| Feature | Beetle | Python | C++ | Java | Rust |
|---------|--------|--------|-----|------|------|
| **Financial Decimals** | ✅ Native | ❌ Library | ❌ No | ❌ Library | ❌ Library |
| **Memory Safety** | ✅ Safe + Unsafe | ✅ Safe | ❌ Manual | ✅ GC | ✅ Borrow Checker |
| **Multiple Inheritance** | ✅ Yes | ✅ Yes | ✅ Yes | ❌ No | ❌ No |
| **LLVM Native** | ✅ Direct | ❌ Interpreted | ❌ Via Clang | ❌ JVM | ✅ Direct |
| **Async/Await** | ✅ Built-in | ✅ asyncio | ❌ Library | ❌ No | ✅ Built-in |

---

## Quick Start

### Installation

```bash
# Install Beetle toolchain
curl -sSL https://get.beetle-lang.org | sh

# Verify installation
btlc --version
```

### Hello World

```btl
module hello

action main() {
    println("Hello, Beetle! 🪲")
}
```

```bash
btlc hello.btl -o hello
./hello
```

---

## Language Guide

### 1. Module System

Beetle uses a clean module system with explicit imports:

```btl
module myapp
use net.http, db.postgres, json

# Your code here
```

### 2. Type System

#### Primitive Types
```btl
# Integers (signed and unsigned)
let age: i32 = 25
let count: u64 = 1000000

# Floating point
let pi: float64 = 3.14159
let temp: float32 = 98.6

# Text and data
let name: string = "Alice"
let data: bytes = b"binary data"
let flag: bool = true
let letter: char = 'A'
```

#### Financial Decimals
```btl
# Exact decimal arithmetic - no floating point errors!
let price: decimal(12,2) = 19.99    # 12 digits, 2 decimal places
let quantity: i32 = 3
let total = price * quantity        # Exactly 59.97, not 59.97000000001

# Banking calculations
let balance: decimal(18,2) = 1000.00
let interest_rate: decimal(5,4) = 0.0325
let interest = balance * interest_rate  # Exact: 32.50
```

#### Collections
```btl
# Lists (dynamic arrays)
let numbers: list[i32] = [1, 2, 3, 4, 5]
numbers.push(6)
let first = numbers[0]

# Maps (hash tables)
let scores: map[string, i32] = {
    "Alice": 95,
    "Bob": 87,
    "Charlie": 92
}
scores["David"] = 88

# Tuples (fixed-size heterogeneous)
let point: (i32, i32) = (10, 20)
let (x, y) = point  # Destructuring
```

### 3. Functions (Actions)

#### Basic Functions
```btl
action greet(name: string) -> string {
    return "Hello, " + name + "!"
}

action add(a: i32, b: i32) -> i32 {
    return a + b
}
```

#### Advanced Features
```btl
# Function overloading
action log(message: string) {
    println(message)
}

action log(message: string, level: i32) {
    println("[" + level + "] " + message)
}

# Named parameters with defaults
action connect(
    host: string,
    port: i32 = 5432,
    user: string,
    password: string,
    timeout: i32 = 30
) -> Connection {
    # Implementation
}

# Call with named parameters (any order)
let conn = connect(
    user="alice",
    password="secret123",
    host="db.example.com"
)
```

#### Async Functions
```btl
async action fetch_user(id: i64) -> Result[User, Error] {
    let response = await http.get("/api/users/" + id.to_string())?
    let user = json.parse[User](response.body)?
    return Ok(user)
}

async action main() {
    let user = await fetch_user(123)?
    println("User: " + user.name)
}
```

### 4. Object-Oriented Programming

#### Basic Objects
```btl
object BankAccount {
    var id: i64
    var balance: decimal(18,2)
    var account_type: string

    # Constructor
    ctor(id: i64, initial_balance: decimal(18,2), acc_type: string) {
        this.id = id
        this.balance = initial_balance
        this.account_type = acc_type
    }

    # Methods
    action deposit(amount: decimal(18,2)) -> bool {
        if amount <= 0.00 {
            return false
        }
        this.balance = this.balance + amount
        return true
    }

    action withdraw(amount: decimal(18,2)) -> bool {
        if amount <= 0.00 || amount > this.balance {
            return false
        }
        this.balance = this.balance - amount
        return true
    }

    action get_balance() -> decimal(18,2) {
        return this.balance
    }
}
```

#### Multiple Inheritance
```btl
interface Auditable {
    action get_audit_trail() -> list[AuditEntry]
    action log_transaction(transaction: Transaction)
}

interface Reportable {
    action generate_statement() -> Statement
    action get_monthly_summary() -> MonthlySummary
}

object PremiumAccount extends BankAccount, Auditable, Reportable {
    var audit_log: list[AuditEntry]
    var monthly_fee: decimal(8,2)

    ctor(id: i64, initial_balance: decimal(18,2)) 
        : super(id, initial_balance, "PREMIUM") {
        this.audit_log = []
        this.monthly_fee = 15.00
    }

    # Override parent method
    action withdraw(amount: decimal(18,2)) -> bool {
        let success = super.withdraw(amount)
        if success {
            this.log_transaction(Transaction.withdrawal(amount))
        }
        return success
    }

    # Implement Auditable
    action get_audit_trail() -> list[AuditEntry] {
        return this.audit_log
    }

    action log_transaction(transaction: Transaction) {
        this.audit_log.push(AuditEntry.new(transaction))
    }

    # Implement Reportable
    action generate_statement() -> Statement {
        return Statement.create(this.id, this.balance, this.audit_log)
    }

    action get_monthly_summary() -> MonthlySummary {
        # Implementation
    }
}
```

### 5. Memory Management & Safety

#### Safe Mode (Default)
```btl
action safe_example() {
    let data: list[i32] = [1, 2, 3, 4, 5]
    
    # Bounds checking is automatic
    let value = data[2]  # Safe: returns 3
    
    # This would panic at runtime with bounds check
    # let invalid = data[10]  # Panic: index out of bounds
    
    # Memory is automatically managed
    let large_data = create_large_dataset()
    # Memory automatically freed when out of scope
}
```

#### Unsafe Mode (When You Need Control)
```btl
action low_level_operation() @unsafe {
    # Raw pointer allocation
    let ptr: ptr[i32] = alloc(sizeof(i32) * 1000)
    
    # Direct memory manipulation
    for i in 0..1000 {
        *(ptr + i) = i * i
    }
    
    # Manual memory management
    let sum = 0
    for i in 0..1000 {
        sum = sum + *(ptr + i)
    }
    
    # Must manually free
    free(ptr)
    
    println("Sum: " + sum.to_string())
}
```

### 6. Error Handling

```btl
# Result-based error handling
action divide(a: float64, b: float64) -> Result[float64, string] {
    if b == 0.0 {
        return Err("Division by zero")
    }
    return Ok(a / b)
}

action example_error_handling() {
    # Using ? operator for early return
    let result = divide(10.0, 0.0)?  # Returns Err, function exits
    println("Result: " + result.to_string())  # Never reached
}

action handle_errors_explicitly() {
    match divide(10.0, 2.0) {
        Ok(value) => println("Result: " + value.to_string()),
        Err(error) => println("Error: " + error)
    }
}
```

### 7. Concurrency & Async

```btl
# Concurrent web server example
module webserver
use net.http, json

object ApiServer {
    var port: i32
    var handlers: map[string, Handler]

    ctor(port: i32) {
        this.port = port
        this.handlers = {}
    }

    action register(path: string, handler: Handler) {
        this.handlers[path] = handler
    }

    async action start() {
        let server = http.server(this.port)
        
        while true {
            let request = await server.accept()
            
            # Handle each request concurrently
            spawn handle_request(request, this.handlers)
        }
    }
}

async action handle_request(req: Request, handlers: map[string, Handler]) {
    let handler = handlers.get(req.path)
    
    match handler {
        Some(h) => {
            let response = await h(req)
            await req.respond(response)
        },
        None => {
            await req.respond(Response.not_found())
        }
    }
}
```

### 8. Foreign Function Interface (FFI)

```btl
# C library integration
extern action c_sqrt(x: float64) -> float64
extern action c_malloc(size: u64) -> ptr[u8]
extern action c_free(ptr: ptr[u8])

# Fortran integration for numerical computing
extern fortran action solve_linear_system(
    matrix: ptr[float64],
    vector: ptr[float64],
    size: i32
) -> i32

action scientific_computation() @unsafe {
    let n = 1000
    let matrix = c_malloc(n * n * sizeof(float64)) as ptr[float64]
    let vector = c_malloc(n * sizeof(float64)) as ptr[float64]
    
    # Initialize data...
    
    let result = solve_linear_system(matrix, vector, n)
    
    c_free(matrix as ptr[u8])
    c_free(vector as ptr[u8])
}
```

---

##  Complete Example: Banking API

```btl
module banking_api
use net.http, db.postgres, json, time

# Domain objects
object Account {
    var id: i64
    var owner: string
    var balance: decimal(18,2)
    var created_at: time.DateTime
    var account_type: AccountType

    ctor(id: i64, owner: string, initial_balance: decimal(18,2), acc_type: AccountType) {
        this.id = id
        this.owner = owner
        this.balance = initial_balance
        this.created_at = time.now()
        this.account_type = acc_type
    }

    action deposit(amount: decimal(18,2)) -> Result[Transaction, string] {
        if amount <= 0.00 {
            return Err("Amount must be positive")
        }
        
        this.balance = this.balance + amount
        
        return Ok(Transaction.new(
            this.id,
            TransactionType.Deposit,
            amount,
            this.balance
        ))
    }

    action withdraw(amount: decimal(18,2)) -> Result[Transaction, string] {
        if amount <= 0.00 {
            return Err("Amount must be positive")
        }
        
        if amount > this.balance {
            return Err("Insufficient funds")
        }
        
        this.balance = this.balance - amount
        
        return Ok(Transaction.new(
            this.id,
            TransactionType.Withdrawal,
            amount,
            this.balance
        ))
    }
}

# Database layer
object AccountRepository {
    var db: postgres.Connection

    ctor(db_url: string) {
        this.db = postgres.connect(db_url)?
    }

    async action find_by_id(id: i64) -> Result[Account, string] {
        let query = "SELECT id, owner, balance, created_at, account_type FROM accounts WHERE id = $1"
        let row = await this.db.query_one(query, [id])?
        
        return Ok(Account.new(
            row.get("id"),
            row.get("owner"),
            row.get("balance"),
            AccountType.from_string(row.get("account_type"))
        ))
    }

    async action save(account: Account) -> Result[(), string] {
        let query = "UPDATE accounts SET balance = $1 WHERE id = $2"
        await this.db.execute(query, [account.balance, account.id])?
        return Ok(())
    }
}

# API handlers
object BankingApi {
    var repo: AccountRepository

    ctor(db_url: string) {
        this.repo = AccountRepository.new(db_url)
    }

    async action get_account(req: Request) -> Response {
        let account_id = req.path_param("id").parse[i64]()?
        
        match await this.repo.find_by_id(account_id) {
            Ok(account) => {
                let response_data = {
                    "id": account.id,
                    "owner": account.owner,
                    "balance": account.balance,
                    "type": account.account_type.to_string()
                }
                return Response.json(response_data)
            },
            Err(error) => {
                return Response.error(404, error)
            }
        }
    }

    async action deposit(req: Request) -> Response {
        let account_id = req.path_param("id").parse[i64]()?
        let request_data = json.parse[DepositRequest](req.body)?
        
        let mut account = await this.repo.find_by_id(account_id)?
        
        match account.deposit(request_data.amount) {
            Ok(transaction) => {
                await this.repo.save(account)?
                return Response.json({
                    "success": true,
                    "new_balance": account.balance,
                    "transaction": transaction
                })
            },
            Err(error) => {
                return Response.error(400, error)
            }
        }
    }
}

# Application setup
async action main() {
    let api = BankingApi.new("postgresql://user:pass@localhost/bank")
    
    let server = http.Server.new(8080)
    server.get("/accounts/{id}", api.get_account)
    server.post("/accounts/{id}/deposit", api.deposit)
    server.post("/accounts/{id}/withdraw", api.withdraw)
    
    println("Banking API server starting on port 8080...")
    await server.listen()
}
```

---

## Development Tools

### Beetle Compiler (`btlc`)
```bash
# Compile to native binary
btlc myapp.btl -o myapp

# Compile with optimizations
btlc myapp.btl -O3 -o myapp

# Generate LLVM IR
btlc myapp.btl --emit-llvm

# Cross-compile
btlc myapp.btl --target=x86_64-linux-gnu
```

### Package Manager (`btlpkg`)
```bash
# Initialize new project
btlpkg init myproject

# Add dependencies
btlpkg add net@1.0.0 db@2.1.0

# Install dependencies
btlpkg install

# Publish package
btlpkg publish
```

### Code Formatter (`btlfmt`)
```bash
# Format files
btlfmt src/

# Check formatting
btlfmt --check src/

# Format specific file
btlfmt myfile.btl
```

### REPL (`btlr`)
```bash
# Start interactive REPL
btlr

# Run script
btlr script.btl

# Run with arguments
btlr script.btl --arg1=value --arg2=value
```

---

## Development Roadmap

### Phase 1: Core Language (Q1 2025)
- [x] **Parser & AST** - Complete syntax parsing
- [x] **Basic Types** - Integers, floats, strings, booleans
- [x] **Decimal System** - Fixed-point arithmetic
- [x] **LLVM Backend** - Code generation to native
- [x] **Memory Management** - Safe GC + unsafe manual
- [x] **Basic I/O** - println, file operations

### Phase 2: Advanced Features (Q2 2025)
- [ ] **Object System** - Classes, inheritance, polymorphism
- [ ] **Collections** - Lists, maps, sets with generics
- [ ] **Error Handling** - Result types, try/catch
- [ ] **Async Runtime** - Coroutines, event loop
- [ ] **Module System** - Import/export, package management
- [ ] **Standard Library** - Core functionality

### Phase 3: Production Ready (Q3 2025)
- [ ] **Networking** - HTTP client/server, TCP/UDP
- [ ] **Database Integration** - PostgreSQL, MySQL drivers
- [ ] **JSON/XML** - Serialization libraries
- [ ] **Testing Framework** - Unit testing, mocking
- [ ] **Debugging Tools** - Debugger, profiler
- [ ] **Documentation** - Language reference, tutorials

### Phase 4: Ecosystem (Q4 2025)
- [ ] **Web Framework** - High-level web development
- [ ] **ORM** - Database object mapping
- [ ] **Package Registry** - Public package repository
- [ ] **IDE Integration** - LSP server, syntax highlighting
- [ ] **Performance Optimization** - JIT compilation options
- [ ] **Mobile/WASM** - Cross-platform compilation

---

## Language Reference

### Grammar (Extended BNF)

```ebnf
Program       = { ModuleDecl | UseDecl | Decl } ;

ModuleDecl    = "module" Identifier ;
UseDecl       = "use" ImportPath { "," ImportPath } ;
ImportPath    = Identifier { "." Identifier } ;

Decl          = ActionDecl | ObjectDecl | RecordDecl | InterfaceDecl 
              | ExternDecl | VarDecl ;

ActionDecl    = [ "async" ] "action" Identifier 
                "(" [ ParamList ] ")" [ "->" Type ] 
                ( Block | ";" ) ;

ParamList     = Param { "," Param } ;
Param         = Identifier ":" Type [ "=" Expr ] ;

ObjectDecl    = "object" Identifier [ InheritanceClause ] Block ;
InheritanceClause = "extends" TypeList ;
TypeList      = Type { "," Type } ;

Block         = "{" { Stmt } "}" ;

Stmt          = VarDecl | Assignment | IfStmt | WhileStmt | ForStmt 
              | MatchStmt | ReturnStmt | BreakStmt | ContinueStmt
              | ExprStmt | Block ;

VarDecl       = ( "let" | "var" ) Identifier [ ":" Type ] "=" Expr ;
Assignment    = LValue "=" Expr ;
LValue        = Identifier | MemberExpr | IndexExpr | DerefExpr ;

IfStmt        = "if" Expr Block [ "else" ( Block | IfStmt ) ] ;
WhileStmt     = "while" Expr Block ;
ForStmt       = "for" Identifier "in" Expr Block ;
MatchStmt     = "match" Expr "{" { MatchArm } "}" ;
MatchArm      = Pattern "=>" ( Block | Expr ) ;

ReturnStmt    = "return" [ Expr ] ;
BreakStmt     = "break" [ Expr ] ;
ContinueStmt  = "continue" ;

Expr          = AssignExpr ;
AssignExpr    = LogicalOrExpr [ AssignOp AssignExpr ] ;
LogicalOrExpr = LogicalAndExpr { "||" LogicalAndExpr } ;
LogicalAndExpr = EqualityExpr { "&&" EqualityExpr } ;
EqualityExpr  = RelationalExpr { ( "==" | "!=" ) RelationalExpr } ;
RelationalExpr = AdditiveExpr { ( "<" | ">" | "<=" | ">=" ) AdditiveExpr } ;
AdditiveExpr  = MultiplicativeExpr { ( "+" | "-" ) MultiplicativeExpr } ;
MultiplicativeExpr = UnaryExpr { ( "*" | "/" | "%" ) UnaryExpr } ;
UnaryExpr     = { ( "!" | "-" | "+" | "*" | "&" ) } PrimaryExpr ;

PrimaryExpr   = Literal | Identifier | TupleExpr | ListExpr | MapExpr
              | CallExpr | MemberExpr | IndexExpr | "(" Expr ")" ;

CallExpr      = PrimaryExpr "(" [ ArgList ] ")" ;
MemberExpr    = PrimaryExpr "." Identifier ;
IndexExpr     = PrimaryExpr "[" Expr "]" ;

ArgList       = Arg { "," Arg } ;
Arg           = [ Identifier "=" ] Expr ;

TupleExpr     = "(" [ Expr { "," Expr } [ "," ] ] ")" ;
ListExpr      = "[" [ Expr { "," Expr } ] "]" ;
MapExpr       = "{" [ MapEntry { "," MapEntry } ] "}" ;
MapEntry      = Expr ":" Expr ;

Type          = PrimitiveType | UserType | PointerType | ReferenceType 
              | TupleType | ListType | MapType ;
PrimitiveType = "i8" | "i16" | "i32" | "i64" | "i128"
              | "u8" | "u16" | "u32" | "u64" | "u128"
              | "float32" | "float64" | "bool" | "char" 
              | "string" | "bytes" ;
UserType      = Identifier [ "[" TypeList "]" ] ;
PointerType   = "ptr" "[" Type "]" ;
ReferenceType = "ref" "[" Type "]" ;
TupleType     = "(" [ Type { "," Type } ] ")" ;
ListType      = "list" "[" Type "]" ;
MapType       = "map" "[" Type "," Type "]" ;

Literal       = IntLiteral | FloatLiteral | DecimalLiteral 
              | StringLiteral | BoolLiteral | CharLiteral ;

Identifier    = ( Letter | "_" ) { Letter | Digit | "_" } ;
```

---

### Development Setup
```bash
# Clone repository
git clone https://github.com/CNJM-Technologies-INC/beetle.git
cd beetle

# Install dependencies (Rust toolchain required)
cargo install --path .

# Run tests
cargo test

# Build documentation
cargo doc --open
```

### Community

- **Discussions**: [Ask questions and share ideas](cnjmtechnologiesinc@gmail.com)
- **Twitter**: [@beetle_lang](https://x.com/CamreshJames)

---

## License

Freeeee

---

## Acknowledgments

Beetle draws inspiration from many great languages:
- **Python** - Developer ergonomics and readability
- **Rust** - Memory safety and modern tooling
- **C++** - Performance and systems programming
- **Swift** - Clean syntax and type safety
- **Go** - Simplicity and concurrency model
- **COBOL** - Financial precision and business logic

---

<div align="center">

**Ready to try Beetle? [Get Started →](https://beetle-lang.org/docs/getting-started)**

Made by the Beetle community

</div>