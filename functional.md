# Functional Programming and Generics in Ledgr

This document details the **Functional Programming** paradigms and **Java Generics** concepts utilized throughout the Ledgr application (a Spring Boot and JavaFX banking and financial simulator platform).

---

## Part 1: Functional Programming Concepts

### 1. Java Stream API Pipelines
Streams are used extensively to process collections declaratively through intermediate transformations and terminal aggregations.

* **Map & Reduce Aggregation (`map`, `reduce`)**:
  In `BankingApiController.java` (`getDatabaseData` method), total account balance is computed by mapping each account to its current balance and reducing them using an accumulator:
  ```java
  BigDecimal totalBal = accounts.stream()
          .map(a -> a.getCurrentBalance() != null ? a.getCurrentBalance() : BigDecimal.ZERO)
          .reduce(BigDecimal.ZERO, BigDecimal::add);
  ```

* **Filtering & Short-Circuit Evaluation (`filter`, `findFirst`, `orElse`)**:
  In `RealtimeTransactionSimulatorService.java` and `BankingSyncService.java`, streams filter accounts matching criteria with short-circuit termination:
  ```java
  targetAccount = accounts.stream()
          .filter(a -> a.getAccountNumber().equals(preferredAccountNumber))
          .findFirst()
          .orElse(accounts.get(0));
  ```
  And for active deposit accounts:
  ```java
  List<AccountEntity> activeAccounts = accounts.stream()
          .filter(a -> "SAVINGS".equalsIgnoreCase(a.getAccountType()) || "DEPOSIT".equalsIgnoreCase(a.getFiType()))
          .toList();
  ```

* **Slicing & Collecting (`limit`, `toList`)**:
  Used to paginate or cap large transaction result sets into unmodifiable lists:
  ```java
  recentTxns.stream().limit(100).toList();
  ```

---

### 2. Method References (`::`)
Method references provide compact, readable syntax for calling existing methods as lambda expressions.

* **Reference to an Instance Method of an Arbitrary Object of a Particular Type**:
  ```java
  .reduce(BigDecimal.ZERO, BigDecimal::add);
  ```
  Instead of writing `(x, y) -> x.add(y)`, the method reference `BigDecimal::add` is passed directly.

---

### 3. Lambda Expressions (`->`)
Lambda expressions implement Single Abstract Method (SAM) functional interfaces without anonymous inner classes:

* **Comparators & Sorting**:
  In `BankingApiController.java` and `LedgrDesktopApp.java`:
  ```java
  recentTxns.sort((a, b) -> Objects.toString(b.getTransactionTimestamp(), "")
          .compareTo(Objects.toString(a.getTransactionTimestamp(), "")));
  ```

* **Atomic / Map Functions (`computeIfAbsent`)**:
  In `BankingSyncService.java`:
  ```java
  txnsByAccount.computeIfAbsent(accId, k -> new ArrayList<>()).add(rawTxn);
  ```

* **JavaFX Event Handlers & Change Listeners**:
  In `LedgrDesktopApp.java`:
  ```java
  btn.setOnAction(e -> navigateTo(viewId));
  searchField.textProperty().addListener((obs, oldVal, newVal) -> filterAction.run());
  scene.setOnKeyPressed(event -> { /* key navigation logic */ });
  ```

---

### 4. Standard Functional Interfaces (`java.util.function`)

| Functional Interface | Usage in Codebase | Example |
| :--- | :--- | :--- |
| **`Consumer<T>`** | Pub/Sub observer pattern for real-time transactions in `RealtimeTransactionSimulatorService`. | `CopyOnWriteArrayList<Consumer<TransactionEntity>> listeners;`<br>`public void registerListener(Consumer<TransactionEntity> listener)` |
| **`Supplier<T>`** | Lazy fallback supplier in `Optional.orElseGet` within `BankingSyncService`. | `accountRepository.findByAccountNumber(fullAccNum).orElseGet(() -> AccountEntity.builder().accountNumber(fullAccNum).build())` |
| **`Predicate<T>`** | Filter conditions passed to `Stream.filter(...)`. | `a -> a.getAccountNumber().equals(preferredAccountNumber)` |
| **`Function<T, R>`** | Key mapping in `computeIfAbsent` and JavaFX property bindings. | `k -> new ArrayList<>()`<br>`cellData -> new SimpleStringProperty(...)` |
| **`Runnable`** | Decoupled UI action callbacks and worker threads in `LedgrDesktopApp`. | `Runnable filterAction = () -> { ... };`<br>`new Thread(() -> { Platform.runLater(() -> ...); }).start();` |
| **`Comparator<T>`** | Comparing and sorting collections of transactions and accounts. | `(a, b) -> b.getTimestamp().compareTo(a.getTimestamp())` |

---

### 5. Monadic `Optional<T>`
Used across Spring Data repositories (`AccountRepository`, `TransactionRepository`) and service layers to handle nullable values safely without defensive null checks:
```java
Optional<AccountEntity> findByAccountNumber(String accountNumber);
Optional<TransactionEntity> findByTxnId(String txnId);
```
Handling patterns used:
* `.orElse(accounts.get(0))` — Immediate default fallback.
* `.orElseGet(() -> new Entity())` — Lazy evaluation avoiding unneeded object allocation.

---

### 6. Immutability & Modern Functional Data Modeling
* **Java Records**: Pure, immutable carrier types with value-based semantics:
  * `MerchantCategorizerUtil.CategorizationResult(String category, String merchantPayee)` in `MerchantCategorizerUtil.java`.
  * `RealtimeTransactionSimulatorService.MockScenario(...)` in `RealtimeTransactionSimulatorService.java`.
* **Immutable Collections**: Factory methods creating read-only snapshots:
  * `List.of(...)`
  * `Map.of(...)`

---

## Part 2: Generics Concepts

### 1. Generic Interfaces and Classes (Parameterized Types)

* **Spring Data JPA Repositories**:
  Generic inheritance where the repository specifies the managed entity `T` and identifier `ID`:
  ```java
  public interface AccountRepository extends JpaRepository<AccountEntity, String>
  public interface TransactionRepository extends JpaRepository<TransactionEntity, String>
  public interface RecurringRenewalRepository extends JpaRepository<RecurringRenewalEntity, Long>
  ```

* **Spring Web Framework Wrappers**:
  Generics specify payload response types:
  ```java
  ResponseEntity<Map<String, Object>>
  ResponseEntity<List<TransactionEntity>>
  ```

* **JavaFX Generic UI Components**:
  In `LedgrDesktopApp.java`:
  * `TableView<TransactionEntity>` — Generic container bound to transaction records.
  * `TableColumn<TransactionEntity, String>` — Two type parameters representing row type (`S`) and cell data type (`T`).
  * `TableCell<TransactionEntity, String>`
  * `ComboBox<BigDecimal>`, `ComboBox<String>`

---

### 2. Generic Collections & Concurrent Data Structures
Strongly typed collections guarantee compile-time safety and eliminate runtime `ClassCastException`:
* Standard collections: `List<TransactionEntity>`, `List<AccountEntity>`, `List<String>`.
* Key-Value maps: `Map<String, Object>`, `Map<String, BigDecimal>`, `Map<String, List<Map<String, Object>>>`.
* Thread-safe generic structures:
  * `CopyOnWriteArrayList<Consumer<TransactionEntity>>` (nested generic collection with functional interfaces).
  * `ConcurrentLinkedDeque<TransactionEntity>` (generic lock-free queue for streaming).
* JavaFX observables: `ObservableList<TransactionEntity>`, `ReadOnlyObjectWrapper<T>`.

---

### 3. Generic Wildcards (`?`) & Type-Safe Casting
In `BankingSyncService.java`, **unbounded wildcards** (`List<?>`, `Map<?, ?>`) are used with pattern matching and `instanceof` to safely inspect loosely-typed JSON structures before casting:
```java
@SuppressWarnings("unchecked")
private static List<String> castStringList(Object obj) {
    if (obj instanceof List<?>) {
        return (List<String>) obj;
    }
    return Collections.emptyList();
}

@SuppressWarnings("unchecked")
private static Map<String, Object> castMap(Object obj) {
    if (obj instanceof Map<?, ?>) {
        return (Map<String, Object>) obj;
    }
    return Collections.emptyMap();
}
```

---

### 4. Diamond Operator (`<>`) & Local Type Inference
* **Diamond Operator (`<>`)**: Eliminates verbosity during instantiation:
  ```java
  new ArrayList<>()
  new LinkedHashMap<>()
  new TableCell<>()
  new TableColumn<>()
  ```
* **Lambda Parameter Type Inference**:
  The Java compiler infers lambda parameter types from target functional interfaces automatically:
  ```java
  // Inferred as (TransactionEntity a, TransactionEntity b)
  txns.sort((a, b) -> ...);
  ```

