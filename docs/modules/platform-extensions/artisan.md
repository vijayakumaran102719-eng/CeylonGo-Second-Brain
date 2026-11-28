# Artisan and Small Business

**Scope** Platform extension or separately tracked capability · **Owner** Pending confirmation (Marketplace reviewer)

## Purpose and requirements

Browse shops and products, manage listings and reservations, and review marketplace content. This note records observed scope. Confirm extension acceptance requirements with the owner.

## Workflow

Discover a shop → inspect a product → reserve where supported → provider processes collection.

## Architecture and contract

| Area | Evidence |
| --- | --- |
| Frontend | Artisan feature routes and provider product UI |
| Backend | MVP artisans.py and historical Artisan services |
| API | GET /api/v1/artisan-listings |
| Data | Listings, showcase items, reservations and stock in the applicable profile. |
| Integrations | Media and category workflows; sponsorship is a separate scope. |

## Implementation, verification and limitations

Implementation exists. A historical backend completion report covers its feature specification; selected-pair acceptance is unverified.

## Evidence and related notes

Frontend d6c9814; backend c6e4394 plus Artisan work at the 311768c checkout. See the [source inventory](../../project/source-inventory.md), [verification ledger](../../quality/verification-ledger.md) and [known issues](../../quality/known-issues.md).
