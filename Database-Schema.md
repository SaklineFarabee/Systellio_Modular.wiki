Database Schema (demo_crm.sql)

The database schema defines the core data structures for the CRM. Key tables include:

  

| Table Name | Description | Key Fields |
| --- | --- | --- |
| `activity_logs` | Tracks user actions within the system. | `user_id`, `action`, `description`, `entity_type`, `timestamp` |
| `campaigns` | Manages marketing campaigns. | `campaign_name`, `campaign_type`, ``budget`, `start_date`, `end_date`, `status` |
| `client_notes` | Stores notes related to clients. | `client_id`, `author`, `note`, `created_at` |
| `companies` | Stores company information. | `company_name`, `assigned_agent`, `company_email`, `company_website` |
| `contacts` | Stores contact persons within companies. | `name`, `email`, `phone`, `designation`, `company_id` |
| `deals` | Manages sales deals and opportunities. | `deal_name`, `deal_value`, `stage`, `link_company`, `sales_officer` |
| `designations` | Defines user roles/designations. | `title` |
| `subtasks` | Sub-tasks associated with main tasks. | `task_id`, `title`, `is_done` |
| `tasks` | Manages tasks and assignments. | `title`, `description`, `assigned_to`, `priority`, `status`, `due_date` |
| `users` | Manages user accounts and roles. | `name`, `username`, `email`, `password`, `role`, `status` |