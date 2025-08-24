# Solana Counter

This is the first project from the [Build on Solana](https://www.risein.com/courses/build-on-solana) course. This project builds a simple program that stores a counter value (`u32`) in an account, supporting increment/decrement (with parameter), update, and reset operations.

## Project Structure

- `src/lib.rs` — Entrypoint and `process_instruction()` handler. Reads/writes `CounterAccount` using Borsh.
- `src/instruction.rs` — Instruction enum and `unpack()` for `instruction_data` parsing.
- `Cargo.toml` — Dependencies (`borsh`, `solana-program`, etc.).

## State

```rust
#[derive(Debug, BorshDeserialize, BorshSerialize)]
pub struct CounterAccount {
    pub counter: u32,
}
```

- Deserialize: `CounterAccount::try_from_slice(&account.data.borrow())`
- Serialize: `counter_account.serialize(&mut &mut account.data.borrow_mut()[..])`

## Instructions and Encoding

Defined in `src/instruction.rs`:

```rust
pub enum CounterInstruction {
    Increment(u32),      // add amount to counter
    Decrement(u32),      // subtract amount (non-negative)
    Update(UpdateArgs),  // set counter to value
    Reset,               // set counter to 0
}
```

- First byte = tag:
  - `0` = Increment
  - `1` = Decrement
  - `2` = Update
  - `3` = Reset
- Payload:
  - Increment/Decrement: 4-byte little-endian `u32`
  - Update: 4-byte little-endian `u32` inside `UpdateArgs { value }`
  - Reset: none

Examples:

- Increment by 5 → `[0, 5, 0, 0, 0]`
- Decrement by 2 → `[1, 2, 0, 0, 0]`
- Update to 33 → `[2, 33, 0, 0, 0]`
- Reset → `[3]`

## Program Flow

- `entrypoint!(process_instruction);`
- `process_instruction(_program_id, accounts, instruction_data)`:
  1. Parse: `CounterInstruction::unpack(instruction_data)?`
  2. Get target account: `next_account_info(&mut accounts.iter())?`
  3. Deserialize → apply logic → serialize back
  4. `Ok(())`

Logic:

- Increment(amount): `counter = counter.saturating_add(amount)` (recommended)
- Decrement(amount): `counter = counter.saturating_sub(amount)` (no underflow)
- Update(value): `counter = value`
- Reset: `counter = 0`

## Build & Test

```bash
cd counter
cargo build
cargo test -- --nocapture
```

The unit test (inline in `src/lib.rs`) exercises increment/decrement/update/reset with encoded instruction bytes.
