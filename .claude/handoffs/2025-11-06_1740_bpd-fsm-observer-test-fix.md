# Session Handoff: BPD FSM Observer Test Fix

**Date:** 2025-11-06 17:40
**Previous Session:** VHDL serialization migration + test cleanup
**Current Goal:** Get `test_bpd_fsm_observer_progressive.py` working
**Next Session Owner:** Use `.claude/agents/cocotb-integration-test` agent

---

## Context: What We Just Did

### 1. Inlined Git Submodules (Completed ✅)

**What:** Converted 4 git submodules to regular directories
- `libs/forge-vhdl/`
- `libs/moku-models/`
- `libs/riscure-models/`
- `tools/forge-codegen/`

**Why:** Simpler workflow, single repository

**Impact:** All previously external code is now tracked directly in this repo

---

### 2. VHDL Serialization Package Migration (Completed ✅)

**What:** Moved VHDL packages from `tools/forge-codegen/vhdl/` → `libs/forge-vhdl/vhdl/packages/`

**Old names → New names:**
```
basic_app_types_pkg.vhd    → forge_serialization_types_pkg.vhd
basic_app_voltage_pkg.vhd  → forge_serialization_voltage_pkg.vhd
basic_app_time_pkg.vhd     → forge_serialization_time_pkg.vhd
```

**Also added:**
- `forge_common_pkg.vhd` (from BPD) - FORGE_READY control scheme

**Current structure:**
```
libs/forge-vhdl/vhdl/packages/
├── forge_common_pkg.vhd                     # From BPD (NEW)
├── forge_serialization_types_pkg.vhd        # Migrated + renamed
├── forge_serialization_voltage_pkg.vhd      # Migrated + renamed
├── forge_serialization_time_pkg.vhd         # Migrated + renamed
├── forge_voltage_3v3_pkg.vhd                # Existing
├── forge_voltage_5v0_pkg.vhd                # Existing
├── forge_voltage_5v_bipolar_pkg.vhd         # Existing
└── forge_lut_pkg.vhd                        # Existing
```

**Removed:**
- ❌ `tools/forge-codegen/forge_codegen/vhdl/` (entire directory deleted)

**Documentation:**
- See: `VHDL_SERIALIZATION_MIGRATION.md` in repo root

---

### 3. BPD Test Directory Cleanup (Completed ✅)

**What:** Cleaned `bpd-tiny-vhdl/tests/` to focus on FSM observer tests only

**Removed:**
- ❌ `bpd_forge_tests/` - Different test suite
- ❌ `test_bpd_forge_progressive.py` - Forge architecture tests
- ❌ `mcc/` - Deployment artifacts
- ❌ `sim_build/` - Build artifacts
- ❌ `README_FORGE_VHDL_INTEGRATION.md` - Outdated doc
- ❌ `__pycache__/` - Python cache

**Kept:**
```
bpd-tiny-vhdl/tests/
├── bpd_fsm_observer_tests/          # FSM observer test suite
│   ├── __init__.py
│   ├── bpd_fsm_observer_constants.py
│   ├── P1_bpd_fsm_observer_basic.py
│   ├── P2_bpd_fsm_observer_intermediate.py
│   └── P3_bpd_fsm_observer_comprehensive.py
├── BPD-002v2.yaml                   # Config (kept for later)
├── run.py                           # Test runner
├── test_bpd_fsm_observer_progressive.py  # Entry point
├── test_configs.py                  # Cleaned (1 config only)
└── README.md                        # NEW documentation
```

**Updated:**
- `test_configs.py` - NOW references new VHDL package locations:
  ```python
  FORGE_VHDL_PKG / "forge_serialization_types_pkg.vhd",
  FORGE_VHDL_PKG / "forge_serialization_voltage_pkg.vhd",
  FORGE_VHDL_PKG / "forge_serialization_time_pkg.vhd",
  ```

---

## Current Goal

**Get `test_bpd_fsm_observer_progressive.py` working**

### Expected Command

```bash
cd bpd-tiny-vhdl/tests
python run.py bpd_fsm_observer
```

### Expected Outcome

- ✅ GHDL compiles all VHDL sources
- ✅ CocoTB P1 tests run
- ✅ Output <20 lines (with aggressive filtering)
- ✅ All tests PASS

### Likely Issues to Fix

1. **VHDL package name mismatches**
   - Test constants may still reference old `basic_app_*` names
   - Need to update to `forge_serialization_*` names

2. **Stub files in bpd-tiny-vhdl/src/**
   - Old stub files still exist:
     - `src/basic_app_types_pkg.vhd`
     - `src/basic_app_voltage_pkg.vhd`
     - `src/basic_app_time_pkg.vhd`
   - These are STUBS (minimal placeholders)
   - Should use full implementations from `libs/forge-vhdl/` instead

3. **Import path issues**
   - After cleanup, relative paths may have changed
   - Check Python imports in test files

---

## Available Resources

### Agent to Use

**`.claude/agents/cocotb-integration-test/`**
- Specialist in CocoTB progressive testing
- Knows forge-vhdl testing standards
- Can run tests, identify issues, apply fixes
- See agent.md for full capabilities

**How to use:**
```
Use the Task tool with subagent_type="general-purpose" and load the cocotb-integration-test agent context.
```

### External Reference Files (IMPORTANT!)

**Original uncleaned tests exist at:**
```
/Users/vmars20/TTOP/BPD-002v2/bpd-tiny-vhdl/tests/
```

**This directory contains:**
- ✅ `bpd_forge_tests/` - Forge architecture tests (we removed this)
- ✅ `test_bpd_forge_progressive.py` - Worth examining for patterns
- ✅ All the "cruft" we just deleted (mcc/, sim_build/, etc.)

**Why this matters:**
- If we broke something during cleanup, we can reference the originals
- The forge tests show working examples of the test infrastructure
- Can copy back files if needed

### Key Documentation

**In this repo:**
- `VHDL_SERIALIZATION_MIGRATION.md` - Migration details
- `bpd-tiny-vhdl/tests/README.md` - Test structure and usage
- `libs/forge-vhdl/CLAUDE.md` - Testing standards (authoritative)
- `libs/forge-vhdl/docs/COCOTB_TROUBLESHOOTING.md` - Problem/solution guide

**Agent definition:**
- `.claude/agents/cocotb-integration-test/agent.md`

---

## Test Configuration Details

### Current test_configs.py

```python
TESTS_CONFIG = {
    "bpd_fsm_observer": TestConfig(
        name="bpd_fsm_observer",
        sources=[
            # Serialization packages (forge-vhdl) - UPDATED PATHS
            FORGE_VHDL_PKG / "forge_serialization_types_pkg.vhd",
            FORGE_VHDL_PKG / "forge_serialization_voltage_pkg.vhd",
            FORGE_VHDL_PKG / "forge_serialization_time_pkg.vhd",

            # FSM Observer dependencies (forge-vhdl)
            FORGE_VHDL_PKG / "forge_voltage_5v_bipolar_pkg.vhd",
            FORGE_VHDL_DEBUG / "fsm_observer.vhd",

            # Core FSM
            SRC_DIR / "basic_probe_driver_custom_inst_main.vhd",

            # Wrapper with observer
            PROJECT_ROOT / "CustomWrapper_test_stub.vhd",
            PROJECT_ROOT / "CustomWrapper_bpd_with_observer.vhd",
        ],
        toplevel="customwrapper",
        test_module="test_bpd_fsm_observer_progressive",
        category="integration",
    ),
}
```

**Key paths:**
```python
FORGE_VHDL = PROJECT_ROOT.parent / "libs" / "forge-vhdl"
FORGE_VHDL_PKG = FORGE_VHDL / "vhdl" / "packages"
FORGE_VHDL_DEBUG = FORGE_VHDL / "vhdl" / "debugging"
```

### BPD Source Files Status

**STUBS (need replacement):**
- `bpd-tiny-vhdl/src/basic_app_types_pkg.vhd` - 40 lines, minimal
- `bpd-tiny-vhdl/src/basic_app_voltage_pkg.vhd` - 42 lines, minimal
- `bpd-tiny-vhdl/src/basic_app_time_pkg.vhd` - 42 lines, minimal

**Full implementations (in libs/forge-vhdl):**
- `libs/forge-vhdl/vhdl/packages/forge_serialization_types_pkg.vhd` - 65 lines
- `libs/forge-vhdl/vhdl/packages/forge_serialization_voltage_pkg.vhd` - 335 lines
- `libs/forge-vhdl/vhdl/packages/forge_serialization_time_pkg.vhd` - 150+ lines

**Action needed:**
- Delete stubs OR update `test_configs.py` to use libs/forge-vhdl versions

---

## Test Files to Check

### bpd_fsm_observer_constants.py

**Line 24-26 may still reference old stubs:**
```python
HDL_SOURCES = [
    # Packages
    SRC_DIR / "basic_app_types_pkg.vhd",     # STUB - should use forge-vhdl?
    SRC_DIR / "basic_app_voltage_pkg.vhd",   # STUB - should use forge-vhdl?
    SRC_DIR / "basic_app_time_pkg.vhd",      # STUB - should use forge-vhdl?
    ...
]
```

**May need to update to:**
```python
HDL_SOURCES = [
    # Serialization packages (forge-vhdl)
    FORGE_VHDL_PKG / "forge_serialization_types_pkg.vhd",
    FORGE_VHDL_PKG / "forge_serialization_voltage_pkg.vhd",
    FORGE_VHDL_PKG / "forge_serialization_time_pkg.vhd",
    ...
]
```

### P1/P2/P3 test files

**Check imports** - May reference old package names in comments/strings

---

## Decision Points for Next Session

### 1. Stub Files in bpd-tiny-vhdl/src/

**Option A:** Delete stubs, use forge-vhdl packages everywhere
- Cleaner, single source of truth
- Requires updating test constants

**Option B:** Keep stubs for BPD-specific tests
- If stubs are sufficient for FSM observer tests
- Less churn, faster to get tests working

**Recommendation:** Try Option B first (get tests working), then Option A (clean up)

### 2. VHDL Package Naming in Tests

**Current state:**
- `test_configs.py` uses NEW names (`forge_serialization_*`)
- `bpd_fsm_observer_constants.py` may use OLD names (`basic_app_*`)

**Action:** Make consistent (probably update constants.py)

### 3. External Reference Usage

If issues arise:
1. Check `/Users/vmars20/TTOP/BPD-002v2/bpd-tiny-vhdl/tests/test_bpd_forge_progressive.py`
2. See how it structures tests
3. Copy working patterns

---

## Execution Plan for Next Session

### Step 1: Analyze Before Running

```bash
# Check current file structure
ls -la bpd-tiny-vhdl/tests/
ls -la bpd-tiny-vhdl/src/

# Check package references
grep -r "basic_app" bpd-tiny-vhdl/tests/bpd_fsm_observer_tests/
```

### Step 2: Fix Obvious Issues

- Update `bpd_fsm_observer_constants.py` HDL_SOURCES if needed
- Verify paths in test_configs.py
- Check for import errors

### Step 3: Run Test

```bash
cd bpd-tiny-vhdl/tests
python run.py bpd_fsm_observer
```

### Step 4: Fix Errors Iteratively

- GHDL compilation errors → Fix VHDL package issues
- Import errors → Fix Python paths
- Test failures → Fix test logic (unlikely - tests were working before)

### Step 5: Verify Success

- [ ] Tests run without errors
- [ ] P1 output <20 lines
- [ ] All tests PASS

---

## Quick Reference Commands

```bash
# Navigate to tests
cd /Users/vmars20/workspace/BPD-Debug/bpd-tiny-vhdl/tests

# List available tests
python run.py --list

# Run P1 (default, LLM-optimized)
python run.py bpd_fsm_observer

# Run P2 (standard validation)
TEST_LEVEL=P2_INTERMEDIATE python run.py bpd_fsm_observer

# Run with no filtering (debug)
GHDL_FILTER_LEVEL=none python run.py bpd_fsm_observer

# Check external reference
ls /Users/vmars20/TTOP/BPD-002v2/bpd-tiny-vhdl/tests/
```

---

## Success Criteria

✅ **Test runs successfully:**
```
Running test: bpd_fsm_observer
GHDL compilation: PASS
CocoTB simulation: PASS
P1 tests: 3/3 PASS
Output: <20 lines
```

✅ **No VHDL compilation errors**

✅ **No Python import errors**

✅ **Tests match expected behavior** (voltage stairstep progression)

---

## Notes for Agent Usage

### Using cocotb-integration-test Agent

**In interactive mode (Bash approval required):**
1. Agent should analyze files first
2. Identify issues without running
3. Propose fixes
4. User runs commands
5. Agent fixes based on output

**Key agent capabilities:**
- Knows forge-vhdl progressive testing standards
- Can read VHDL and understand test requirements
- Can restructure tests to P1/P2/P3 levels
- Can fix import/path issues

**Agent limitations:**
- May struggle with Bash approval in interactive sessions
- Better for autonomous/CI environments

**Workaround:**
Have user run commands, paste output to agent for analysis/fixes

---

## Related Files Modified This Session

1. `VHDL_SERIALIZATION_MIGRATION.md` (NEW)
2. `libs/forge-vhdl/vhdl/packages/` (4 new files)
3. `libs/forge-vhdl/llms.txt` (updated)
4. `bpd-tiny-vhdl/tests/test_configs.py` (cleaned, updated paths)
5. `bpd-tiny-vhdl/tests/README.md` (NEW)

---

## Previous Session Summary

**Duration:** ~2 hours
**Major achievements:**
1. ✅ Inlined all git submodules (4 modules)
2. ✅ Migrated VHDL packages to libs/forge-vhdl with better naming
3. ✅ Cleaned test directory (removed cruft, kept FSM observer tests)
4. ✅ Updated documentation (migration guide, test README)

**Handoff reason:**
Ready to test but hit interactive Bash approval limitation. Better to start fresh session with agent focused solely on test fixing.

---

**Handoff created:** 2025-11-06 17:40
**Next session goal:** Get FSM observer tests passing
**Estimated time:** 30-60 minutes
**Primary tool:** cocotb-integration-test agent

---

## Quick Start for Next Session

```bash
# 1. Navigate to workspace
cd /Users/vmars20/workspace/BPD-Debug

# 2. Read this handoff
cat .claude/handoffs/2025-11-06_1740_bpd-fsm-observer-test-fix.md

# 3. Check test structure
ls -la bpd-tiny-vhdl/tests/

# 4. Load agent and get to work!
# Use: .claude/agents/cocotb-integration-test/agent.md
```

Good luck! 🚀
