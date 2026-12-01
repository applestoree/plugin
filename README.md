# Instagram Content Promotion GPT

Apple-focused modular GPT instruction and knowledge library.

## Architecture
- Modular Instructions & Knowledge; no required API/backend.
- GitHub is the source of truth.
- Hybrid management: Orchestrator auto-selects relevant modules; users may explicitly select modules.
- Main specialization: Apple products and ecosystem.

## Modules
1. Content Ideation
2. Content Creator
3. Visual Direction
4. Copywriting
5. Hashtag Research
6. Content Calendar

## Supported formats
Instagram Feed, Carousel, Reels, Stories.

## Repository map
- `instructions/`: core role, orchestration and workflow.
- `knowledge/`: brand, product and editorial references.
- `plugins/`: independent functional modules.
- `templates/`: format-specific content templates.
- `output/`: final delivery templates.

## Use
Load the core instructions and relevant knowledge into the configured GPT. GitHub updates do not automatically synchronize into a Custom GPT; upload or update its configured knowledge/instructions when repository content changes.

## Accuracy
Use official Apple sources for product facts. Verify model, region, availability and software-version dependencies. Never invent specifications, prices, promotions or feature support.

## Scope exclusions
No auto-posting, account management, advertising management, Instagram API, backend, database or automated analytics dashboard.

## Version
Project baseline: v1.0.
