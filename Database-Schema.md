# Database Schema

## Overview

The Nexus Ultra Builder database schema is designed as a production-grade, multi-tenant PostgreSQL architecture powered by Supabase. It supports organizations, workspaces, AI services, website building, workflow automation, deployment, analytics, billing, and enterprise collaboration.

The schema follows normalization principles, UUID primary keys, Row Level Security (RLS), auditability, and scalability.

---

# Objectives

- Multi-Tenant Architecture
- Enterprise Security
- High Performance
- Data Integrity
- Scalability
- Modular Design
- Auditability
- Extensibility
- AI Integration
- Production Readiness

---

# High-Level Schema

```text
Organizations
      │
      ▼
Workspaces
      │
      ▼
Projects
      │
      ▼
Websites
      │
      ▼
Pages
      │
      ▼
Components
```

---

# Authentication

## users

Purpose

Application users.

Columns

- id (UUID)
- email
- username
- full_name
- avatar_url
- created_at
- updated_at

---

## profiles

Stores user profile information.

Columns

- id
- user_id
- bio
- website
- company
- timezone
- language
- settings

---

# Organizations

## organizations

Columns

- id
- name
- slug
- description
- logo
- owner_id
- created_at
- updated_at

---

## organization_members

Columns

- id
- organization_id
- user_id
- role
- invited_at
- joined_at

---

# Workspaces

## workspaces

Columns

- id
- organization_id
- name
- slug
- description
- created_at

---

## workspace_members

Columns

- id
- workspace_id
- user_id
- role

---

# Projects

## projects

Columns

- id
- workspace_id
- name
- description
- status
- visibility
- created_at
- updated_at

---

# Website Builder

## websites

Columns

- id
- project_id
- name
- domain
- status
- theme
- published_at

---

## pages

Columns

- id
- website_id
- title
- slug
- content
- seo_title
- seo_description
- is_homepage

---

## layouts

Columns

- id
- website_id
- name
- configuration

---

## components

Columns

- id
- page_id
- type
- properties
- position
- styles

---

## templates

Columns

- id
- name
- category
- thumbnail
- configuration
- version

---

# CMS

## posts

- id
- website_id
- title
- slug
- content
- status

---

## media

- id
- website_id
- filename
- bucket
- mime_type
- size

---

## forms

- id
- website_id
- title
- configuration

---

## form_submissions

- id
- form_id
- submitted_by
- payload
- created_at

---

# AI Platform

## ai_providers

- id
- name
- provider
- enabled

---

## ai_models

- id
- provider_id
- model_name
- capabilities
- status

---

## prompts

- id
- category
- name
- version
- template

---

## prompt_versions

- id
- prompt_id
- version
- content

---

## ai_conversations

- id
- workspace_id
- title
- provider
- model

---

## ai_messages

- id
- conversation_id
- role
- content
- token_usage

---

# AI Agents

## agents

- id
- workspace_id
- name
- description
- provider
- model
- status

---

## agent_tasks

- id
- agent_id
- task
- status
- started_at
- completed_at

---

# Workflow Automation

## workflows

- id
- workspace_id
- name
- trigger
- status

---

## workflow_runs

- id
- workflow_id
- status
- started_at
- finished_at

---

## webhooks

- id
- workspace_id
- name
- endpoint
- secret

---

# Deployment

## deployments

- id
- website_id
- provider
- status
- deployment_url
- commit_sha

---

## domains

- id
- website_id
- domain
- verified

---

# Analytics

## analytics_events

- id
- website_id
- event
- metadata
- created_at

---

## page_views

- id
- website_id
- page_id
- visitor_id
- country
- created_at

---

# Billing

## subscriptions

- id
- organization_id
- plan
- status
- renewal_date

---

## invoices

- id
- subscription_id
- amount
- currency
- status

---

# Notifications

## notifications

- id
- user_id
- title
- message
- type
- read_at

---

# API Keys

## api_keys

- id
- workspace_id
- name
- key_hash
- permissions
- expires_at

---

# Audit Logs

## audit_logs

- id
- organization_id
- user_id
- action
- resource
- metadata
- created_at

---

# Relationships

```text
User
│
├── Organizations
│      │
│      ├── Workspaces
│      │      │
│      │      ├── Projects
│      │      │      │
│      │      │      ├── Websites
│      │      │      │      ├── Pages
│      │      │      │      ├── Components
│      │      │      │      ├── Layouts
│      │      │      │      └── Templates
│      │      │
│      │      ├── AI Agents
│      │      ├── Workflows
│      │      ├── Deployments
│      │      └── Analytics
```

---

# Security

- UUID Primary Keys
- Foreign Key Constraints
- Row Level Security (RLS)
- RBAC
- Audit Logging
- Soft Deletes (where appropriate)
- Timestamp Tracking
- Input Validation

---

# Indexing Strategy

Recommended indexes

- email
- slug
- organization_id
- workspace_id
- project_id
- website_id
- user_id
- created_at
- status

---

# Best Practices

- Use UUIDs for all primary keys.
- Enable RLS on user-facing tables.
- Add foreign key constraints.
- Create indexes for frequently queried columns.
- Track `created_at` and `updated_at`.
- Use JSON columns only for flexible metadata, not core relational data.
- Keep migrations under version control.
- Review schema changes before production deployment.

---

# Future Roadmap

- Event Store
- Feature Flags
- Plugin Registry
- Marketplace Tables
- AI Memory Store
- Vector Embeddings
- Search Index
- Background Job Queue
- Multi-Region Replication
- Data Warehouse Integration

---

# Related Pages

- [[Database]]
- [[Supabase]]
- [[API Architecture]]
- [[Authentication]]
- [[AI Agents]]
- [[Prompt Engine]]
- [[Workflow Automation]]
- [[Deployment]]
- [[Architecture]]
- [[Project Overview]]