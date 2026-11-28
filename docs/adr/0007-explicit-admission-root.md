# ADR 0007: Allow an explicit, operator-provisioned admission root

- Status: Accepted
- Date: 2026-11-28
- Decision owner: Marco Porcellato

## Context

The host-wide admission coordinator lives under a per-user platform default
(on Windows `%LOCALAPPDATA%\commit-ci-preflight-admission`). Two operating-
system accounts on one host therefore get two independent queues, and the
"host-wide" single slot is not host-wide. The only override today is a
test-only variable. A downstream project needs both accounts to admit through
one queue, which requires a root that an operator, not CCP, provisions and
protects.

## Decision

The coordinator root is selected in this order: the CLI option
`--admission-root <ABSOLUTE_PATH>` (accepted by every command that uses
admission: `run`, `benchmark`, `guard exec`, `admission status`, `admission
reconcile`), then the `CCP_ADMISSION_ROOT` environment
variable, then the unchanged platform default. With neither set, behavior is
byte-for-byte the previous behavior. An empty value from the option or the
variable is an error, never a fallback.

An explicit root is a trust boundary. CCP applies every existing rule of the
default root (absolute, no dot components, no unresolved variables or home
shorthand, no symbolic-link component, not temporary, not the current
directory or below, not the repository or inside it for `run`) and adds:

- the directory must already exist and be a directory; CCP never creates it;
- on Unix it must not be world-writable;
- on Windows no existing component may carry the reparse-point attribute,
  because `std` reports only name-surrogate links as symbolic links.

The ownership marker, layout validation, lock, ticket, and lease rules inside
the root are identical for default and explicit roots. An existing empty
explicit directory is treated as uninitialized by read-only `admission status`
and `reconcile` preview, and is initialized by the first admission. The default
root keeps its previous semantics.

CCP does not inspect Windows ACLs. The operator chooses which accounts may use
the root; files CCP creates inside inherit the directory's ACLs on Windows. On
Unix CCP keeps its private file modes, so cross-account sharing is not
provided.

`admission status` moves from schema `2.0` to `2.1` and adds `root_source`
(`platform_default`, `environment`, `cli`) and `root`. `root` is the path for an
explicit root and `null` for the platform default, which preserves the status
contract that omits user-profile paths. `admission reconcile` gains the bounded
reason category `invalid_explicit_root`. Receipt, policy, configuration,
ticket, lease, and marker schemas do not change.

The option is declared per command, not globally, because the public help of
commands that never use admission (root help, `plan`, `verify`) is pinned
byte-for-byte by the compatibility baseline.

## Consequences

Benefits:

- operators can make the host-wide slot genuinely host-wide across accounts;
- the selected root and its source are visible evidence in status;
- default behavior and every existing validation are unchanged.

Costs:

- the status schema changes, so strict consumers of `2.0` must accept `2.1`;
- the operator owns provisioning, ACLs, and lifetime of the shared root;
- Windows cross-account contention is not natively qualified and Windows
  reconciliation remains unsupported;
- a principal with write access to the root can disturb admission for every
  account that uses it.

## Rejected alternatives

- **Create the explicit root implicitly:** would let a typo or a hostile
  environment create shared state with default permissions.
- **Fall back to the default on an empty value:** silently splits the queue.
- **Weaken the temporary-directory rule for tests:** tests use a non-temporary
  scratch location instead.
- **Inspect or set Windows ACLs from CCP:** a larger trust surface that needs
  native qualification; deferred.
- **Keep status schema `2.0` with extra fields:** silently changes a
  versioned contract; the compatibility policy requires an explicit transition.
- **Print the default root in status:** exposes user-profile paths that status
  deliberately omits.

## Verification gates

1. Precedence tests: option over environment over default, with an injected
   lookup; default selection unchanged.
2. Each validation failure, the repository rule, and non-leaking error text.
3. CLI status reports `root_source` and `root` for option and environment.
4. The foreign-content and ownership-marker rules apply to explicit roots.
5. Formatting, warnings-denied Clippy, all-target tests, and a Windows target
   compile check.
6. Not yet verified: native Windows execution, Windows ACL behavior, and
   cross-account contention.

No push, pull request, merge, or release is authorized by this ADR.
