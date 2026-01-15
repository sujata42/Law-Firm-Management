# Law Firm Management – Documents & E-Filing Module

This repository contains the implementation of the **Documents Management and E-Filing module** for a Law Firm Management System.

The focus of this task is backend structure, data modeling, and functional workflows rather than final UI polish.

---

## Features Implemented

### 1. Document Center
- Centralized document repository
- Documents exist **independent of pleadings**
- Filter documents by:
  - Matter
  - Document type
  - Uploaded date
  - Uploaded by
- View document metadata and versions

### 2. Document Versioning
- Each document supports multiple versions
- Version number auto-incremented (v1, v2, etc.)
- Metadata stored separately from file handling (placeholder logic)

### 3. Document Templates
- Create reusable document templates
- Categorize templates
- List existing templates
- Templates can be used during document creation

### 4. Matter-wise Document Linking
- Documents can be linked to one or more matters
- A matter can build a **filing package** using linked documents

### 5. E-Filing Workspace
End-to-end filing workflow for a matter:

- **Pleadings Upload**
- **Merge Documents (UI placeholder)**
- **Indexing**
- **Signatories**
- **Oath**
- **Filing Review Checklist**
  - Stores completion state using API

---

## Backend Structure

### Database Tables (PostgreSQL)
- `documents`
- `document_versions`
- `document_tags`
- `document_templates`
- `matter_documents` (linking matters and documents)

### API Endpoints
- Upload document metadata (file handling placeholder)
- Create new document versions
- Template CRUD
- Filing checklist API:
