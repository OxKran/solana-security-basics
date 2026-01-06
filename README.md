# Solana Security Basics

A learning repository for Solana smart contract security using the Anchor framework. This project contains a basic token program with intentional educational vulnerabilities and their fixes, serving as a practical reference for common security pitfalls on Solana.

## 🎯 Purpose
This repo documents my journey into Solana security, created as part of my preparation for the Rektoff & Solana Foundation Rust Security Bootcamp. The goal is to build a foundational understanding of how to write *and secure* Solana programs.

## 📁 Project Structure
solana-security-basics/
├── programs/
│ └── basic-token/ # Anchor program with vulnerability examples
├── tests/ # Integration tests
└── README.md # This file


## 🔍 Security Topics Covered
- **Account Validation** - Ensuring the right accounts are passed to instructions
- **PDAs (Program Derived Addresses)** - Correct derivation and validation
- **Authority Checks** - Preventing unauthorized access to privileged instructions
- **Integer Overflow/Underflow** - Safe arithmetic operations
- **Testing Strategy** - Using Anchor tests to verify security properties

## 🛠️ Setup & Usage
```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/solana-security-basics.git
cd solana-security-basics

# Install dependencies
anchor build
anchor test

📚 Learning Resources
Solana Documentation

Anchor Book

Solana Security Best Practices

Neodyme Security Presentation

🚀 Next Steps
Add more vulnerability examples (Reentrancy, CPI issues)

Implement fuzz testing with solana-program-test

Create a security checklist for Solana development

This repository is actively maintained as part of my security education journey. Suggestions and contributions are welcome!

**File 2: `programs/basic-token/src/lib.rs`** (Create this as a simple example)

```rust
//! Basic Token Program with Security Notes
//! Educational example for Solana security learning

use anchor_lang::prelude::*;

declare_id!("Fg6PaFpoGXkYsidMpWTK6W2BeZ7FEfcYkg476zPFsLnS");

#[program]
pub mod basic_token {
    use super::*;

    /// Initializes a new token mint
    /// SECURITY NOTE: In production, add proper signer checks and validation
    pub fn initialize_mint(ctx: Context<InitializeMint>) -> Result<()> {
        // This is a simplified example - real initialization would set more fields
        msg!("Token mint initialized");
        Ok(())
    }

    /// Transfers tokens from one account to another
    /// SECURITY NOTE: This example lacks proper balance checks and validation
    /// that would be required in production
    pub fn transfer(ctx: Context<Transfer>, amount: u64) -> Result<()> {
        // Simplified transfer logic
        // In reality, you would:
        // 1. Check if from has enough balance
        // 2. Update both accounts' balances
        // 3. Validate all accounts properly
        msg!("Transferred {} tokens", amount);
        
        // VULNERABILITY EXAMPLE: No overflow check!
        // let new_balance = from.balance + amount; // Could overflow!
        
        Ok(())
    }
}

// Account structures
#[derive(Accounts)]
pub struct InitializeMint<'info> {
    #[account(init, payer = payer, space = 8 + 82)]
    pub mint: Account<'info, Mint>,
    #[account(mut)]
    pub payer: Signer<'info>,
    pub system_program: Program<'info, System>,
}

#[derive(Accounts)]
pub struct Transfer<'info> {
    #[account(mut)]
    pub from: Account<'info, TokenAccount>,
    #[account(mut)]
    pub to: Account<'info, TokenAccount>,
    pub authority: Signer<'info>,
}

// Account types
#[account]
pub struct Mint {
    pub supply: u64,
    pub decimals: u8,
    pub authority: Pubkey,
}

#[account]
pub struct TokenAccount {
    pub mint: Pubkey,
    pub owner: Pubkey,
    pub balance: u64,
}

