# Changes too big for one step

Keep the system releasable after every step.

## Parallel change (renames, signatures, data shapes)
1. Add the new form beside the old.
2. Make the old form call the new one.
3. Migrate callers in batches.
4. Remove the old form once nothing uses it. Ask first if callers are outside the repository.

## Branch by abstraction (swapping an implementation)
1. Put an interface in front of the current code.
2. Point all callers at the interface.
3. Build the new implementation behind it.
4. Switch over, compare results, then delete the old one.

## Strangler fig (replacing a legacy module or service)
Route one slice of behavior at a time to the new code, with a way to route it back.

## Database schemas
Expand, write to both, backfill, switch reads, stop old writes, then contract. Each phase is a separate deploy.
