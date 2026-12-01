# Mutation Testing: Rules of Thumb

### 1. What to Mutate (High Mutation Score Required: ≥ 80%)
- **Transaction & Ledger Logic:** Math bounds, double-entry balances, rounding rules.
- **Workflow State Engines:** Transitions, terminal state gates, retry policies.
- **Access Control & Auth:** Role evaluations, token expiration validations.
- **Rate Limiters & Circuit Breakers:** Token bucket limits, sliding window boundaries.

### 2. What to Exclude (Do Not Waste Compute)
- **DTOs & POJOs:** Getters, setters, `equals`, `hashCode`, `toString`.
- **Framework Controllers:** Mapping endpoints, validation glue code.
- **Configuration Beans:** Spring `@Configuration` or Micronaut setup classes.
- **Database Migrations & Entities:** Flyway scripts, JPA entity definitions.

### 3. How to Interpret Surviving Mutants
- **Boundary survivor (`<` instead of `<=`)**: You missed the exact edge threshold in your test setup. Add a test asserting `amount == LIMIT`.
- **Negated conditional survivor**: Your test is asserting `assertNotNull()` or checking mocks rather than verifying state.
- **Void method removal survivor**: You failed to verify that a downstream side-effect (e.g., publishing a message to Kafka) actually triggered.
