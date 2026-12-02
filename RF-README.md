# rf-caldiy

Cal.diy (github.com/calcom/cal.diy, MIT) at upstream commit
`ae027bb70e694e2d2c44569f398d6cbcee0389b1`, plus a small patch for Renting Freedom's
self-hosted booking site.

## The patch

- `packages/features/busyTimes/services/getBusyTimes.ts`: when `RF_ISOLATE_BOOKINGS=1`,
  a booking on one event type is not counted as busy time for the user's other event
  types, except between event types that are both listed in `RF_SHARED_EVENT_TYPE_IDS`
  (comma-separated ids).
- `packages/prisma/extensions/booking-idempotency-key.ts`: with the flag on, the booking
  idempotency key is scoped per event type, so two same-time bookings on different event
  types don't collide on `Booking_idempotencyKey_key`.

Both are inert unless `RF_ISOLATE_BOOKINGS=1` is set at runtime.

## Images

`.github/workflows/build-images.yml` builds and pushes:

- `ghcr.io/compoundconsultingai/rf-caldiy-web`
- `ghcr.io/compoundconsultingai/rf-caldiy-api`

The upstream CI workflows were removed from this repo.

`apps/web/calendso.yaml` (an unreferenced upstream example API doc) was dropped because it
contains an example Google OAuth token that GitHub push protection rejects.
