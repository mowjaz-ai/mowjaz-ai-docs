# Mowjaz UI/UX and Branding Brief

## Purpose

This document is a helper brief for the UI/UX and branding team. It explains the main product experience, expected user flows, product areas, and brand direction for Mowjaz.

This is not a technical specification. It should guide the designer and frontend team in understanding what the platform needs to support from a user-experience perspective.

---

## Product Overview

Mowjaz is an AI-powered creative and marketing platform for organizations that need to turn raw material, ideas, and service requests into useful business outputs.

The platform has two main products:

1. **Media Work**
   - Upload media or documents.
   - Generate reels, social posts, images/photos, articles, presentations, and other marketing outputs.
   - Route generated work through review and approval.
   - Store all generated content in a reusable library.

2. **AI Chat and Service RFQ**
   - Chat with AI to create content, ideas, visuals, videos, or written material.
   - Request external services through AI-guided RFQ flows.
   - Let agencies respond through a portal while keeping both sides private until acceptance.

Mowjaz includes three main product areas:

- **Mowjaz Platform**: the main client-facing product.
- **Mowjaz Agency Portal**: the portal where agencies receive service requests and submit quotes.
- **Mowjaz Admin Dashboard**: the internal dashboard for managing clients, agencies, service requests, history, and platform activity.

---

## Brand Direction

Mowjaz should feel like a **creative agency / modern marketing AI platform**.

The experience should feel:

- Creative, polished, and modern.
- Fast and intelligent without feeling complicated.
- Suitable for marketing teams, agencies, founders, executives, and organizations.
- Professional enough for business users, but more visually expressive than a traditional enterprise dashboard.
- AI-powered, but not overly futuristic or robotic.

The brand should communicate:

- Creativity.
- Speed.
- Clarity.
- Trust.
- Organized execution.
- Arabic and English content confidence.

The platform should avoid feeling like:

- A generic chatbot.
- A heavy government-style system.
- A technical developer tool.
- A basic file-upload dashboard.

---

## Core Experience Principles

The Mowjaz experience should be built around these principles:

- **Start from the user's goal**: the user should choose what they want to create or request, not think in technical steps.
- **Use brand memory**: brand information and design preferences should feel like part of the platform intelligence.
- **Make AI outputs reviewable**: generated content should always be easy to inspect, edit, approve, reject, download, or share.
- **Support approval roles**: not every user can approve final content. The UX must make ownership and approval status clear.
- **Keep history visible**: generated content, service requests, quotes, approvals, and conversations should be easy to return to.
- **Protect privacy in RFQs**: customers and agencies should not know each other's identity before acceptance.
- **Make credits visible but not distracting**: users should understand that actions use credits, but the product should still feel smooth.

---

## User Profile and Brand Setup

After login, users should have a profile or workspace setup area where they can define brand and design preferences.

This information will be used later by AI when creating content.

The profile should support:

- Company or brand name.
- Industry or business type.
- Brand description.
- Tone of voice.
- Preferred language style.
- Arabic and English preferences.
- Logo and visual identity assets.
- Brand colors.
- Font or typography preferences if available.
- Design style preferences.
- Preferred content formats.
- Common disclaimers or required wording.
- Words, claims, or styles to avoid.

The UX should make this feel like a simple brand setup, not a technical knowledge-base configuration.

---

## Roles and Permissions

The platform should support different user roles.

Key role logic:

- Some users can generate content but cannot approve it.
- Some users can review and approve content.
- Some users may manage brand settings and team access.
- Admin users can manage platform-level activity from Mowjaz Admin Dashboard.

The UI should clearly show:

- Who created a request.
- Who needs to review it.
- Current approval status.
- Whether the current user can approve, reject, edit, download, or only view.

Suggested status labels:

- Draft
- Generating
- Ready for Review
- Changes Requested
- Approved
- Rejected
- Downloaded / Shared
- Archived

---

# Product 1: Media Work

## Product Goal

Media Work helps users turn raw media and documents into polished marketing and communications content.

The user should be able to upload assets, select the desired outputs, add notes, let AI generate the work, then review, approve, download, share, and store the final content.

## Supported Inputs

The UX should support uploading or attaching:

- Video files.
- Audio files.
- PDF files.
- Other documents or campaign materials where needed.

The upload experience should feel simple and guided. Users should understand what they uploaded and how it will be used.

## Output Selection

After uploading material, the user should be able to select one or multiple outputs.

Possible outputs include:

- Reels.
- Social media posts.
- Images or photos.
- Articles.
- Presentations.
- Captions.
- Campaign content.
- Summaries.
- Other future marketing formats.

The output selection should allow the user to define quantities where relevant.

Examples:

- Number of reels.
- Number of images/photos.
- Number of posts.
- Number of presentation slides.
- Article length or type.
- Preferred format or channel.

## Notes and Instructions

Before generation, the user should be able to add notes and instructions.

These notes should be considered together with:

- Uploaded material.
- Brand information.
- Design preferences.
- Output type.
- Quantity.
- User role and approval flow.

The notes area should encourage natural language. Users should be able to write instructions like:

- "Make it more premium."
- "Use a friendly Kuwaiti tone."
- "Focus on the event impact."
- "Create 3 reels for Instagram."
- "Avoid mentioning prices."

## Generation Result

After the user submits the request, Mowjaz generates the selected outputs.

The generated result area should make it easy to:

- Preview each output.
- Edit content if allowed.
- Compare generated variations.
- See which asset or request generated the content.
- Understand whether the content is still pending approval.
- Send content to the correct approver if needed.

## Review and Approval

Approval is a key part of the Media Work experience.

If the user has approval permission:

- They can approve the content.
- They can reject the content.
- They can request changes.
- They can download or share approved work.

If the user does not have approval permission:

- The content should be sent to the correct approver.
- The user should see that approval is pending.
- The user should not be confused about why they cannot finalize the content.

Approvers should be able to:

- Review generated outputs.
- Add comments.
- Approve.
- Reject.
- Request edits.
- See previous versions and decisions.

## Download, Share, and Library

Once content is approved, users should be able to:

- Download the content.
- Share the content.
- Export it in useful formats.
- Save it in the content library.

The platform should include a page where users can see all generated content.

This library should help users find:

- Reels.
- Posts.
- Images.
- Articles.
- Presentations.
- Drafts.
- Approved content.
- Rejected content.
- Content by project, date, type, or status.

---

# Product 2: AI Chat and Service RFQ

## Product Goal

The AI Chat product allows users to ask Mowjaz for anything related to creative and marketing work.

Users can use the AI to:

- Create images.
- Create videos.
- Write content.
- Brainstorm ideas.
- Ask for marketing support.
- Prepare campaign material.
- Request external services through RFQ.

The chat should feel open and flexible, but when the user asks for a real service request, the AI should guide them into a structured RFQ flow.

## General AI Chat

The chat experience should support natural requests such as:

- "Create a campaign idea for National Day."
- "Generate an image concept for a luxury perfume launch."
- "Write a social media caption in Arabic and English."
- "Create a video idea for a restaurant opening."
- "I need a banner printed for an event."

The AI should use the user's brand profile where relevant.

## RFQ Request Flow

When the user asks for a service that requires an agency or vendor, the AI should identify the service type and collect the required information.

Example:

If the user asks for banner printing, the AI should know what information is needed and ask questions such as:

- What size is needed?
- How many banners?
- What material?
- Is design included or print only?
- Where is the delivery location?
- What is the deadline?
- Is installation required?
- Is there a budget range?
- Are files ready or does the user need design support?

The AI should guide the user through the request step by step, then summarize the request before submission.

## User Review Before Submission

Before sending any RFQ to agencies, the user must review and approve the request.

The review summary should include:

- Service type.
- Requirements.
- Quantity.
- Deadline.
- Location.
- Attachments if any.
- Notes.
- Missing information if any.

The user should be able to:

- Edit the request.
- Add more details.
- Approve and submit.
- Cancel or save as draft.

## Privacy Between Customer and Agency

Before final acceptance:

- The agency should not know who the customer is.
- The customer should not know who the agency is.
- Communication should happen through Mowjaz.
- Questions and answers should be managed through the platform.

This privacy rule is important and should be reflected in the UX.

The interface should avoid exposing:

- Customer name.
- Agency name.
- Direct phone number.
- Direct email.
- Company identity.
- Any hidden identifying detail unless intentionally approved later.

## Agency Questions and Quotes

After the RFQ is sent to the Agency Portal:

- Agencies can see the anonymized request.
- Agencies can ask questions.
- The AI or platform routes questions back to the customer.
- The customer can answer.
- The agency receives the answer.
- Agencies can submit a quote.

The quote should include:

- Price.
- Timeline.
- Scope.
- Assumptions.
- Exclusions.
- Required next steps.

## Customer Acceptance and Finalization

The customer can review received quotes and accept one.

After acceptance:

- The conversation is finalized.
- A summary is generated.
- The agency number/contact can be revealed.
- The next steps become clear.
- The request is saved in history.

The final summary should include:

- Original request.
- Final accepted quote.
- Timeline.
- Agreed scope.
- Agency contact or number.
- Conversation summary.
- Key decisions.

---

# Mowjaz Agency Portal

## Purpose

The Agency Portal is for agencies and vendors who receive service requests from Mowjaz.

The portal should allow agencies to:

- Log in.
- View available or assigned anonymized requests.
- Review service details.
- Ask clarification questions.
- Receive customer answers through Mowjaz.
- Submit quotes.
- Track quote status.
- See accepted, rejected, pending, and closed requests.

The Agency Portal should be simple, direct, and focused on responding quickly.

Agencies should not see customer identity before the platform allows it.

---

# Mowjaz Admin Dashboard

## Purpose

The Admin Dashboard is for the Mowjaz internal team to manage the overall platform.

It should help the team monitor and manage:

- Clients.
- Users.
- Agencies.
- Service requests.
- RFQ history.
- Generated content activity.
- Approval activity.
- Quote activity.
- Credit and subscription usage.
- Issues or escalations.

The dashboard should make it easy to understand what is happening across the platform without exposing unnecessary complexity to end users.

---

# Credits and Subscription Concept

Mowjaz will include a credit-based usage model connected to subscriptions and tiers.

The exact pricing and credit values are not decided yet.

The UI/UX should still support the concept that actions may consume credits, such as:

- Generating reels.
- Generating images.
- Generating posts.
- Generating articles.
- Generating presentations.
- Running AI chat actions.
- Creating or submitting service requests.
- Using advanced generation or high-volume requests.

The user experience should show:

- Current plan or tier.
- Available credits or usage balance.
- Credit usage where appropriate.
- Upgrade or top-up prompts when needed.
- Usage history.

The credit system should feel similar to modern AI tools: clear, predictable, and connected to subscription value.

---

# UI/UX Deliverable Expectations

The UI/UX team should use this brief to understand the required feature set and product flow.

The design work should cover the overall experience for:

- Mowjaz Platform.
- Media Work.
- AI Chat.
- RFQ request flow.
- Content review and approval.
- Generated content library.
- Agency Portal.
- Admin Dashboard.
- Credit and subscription visibility.

The design does not need to define backend architecture or AI model behavior. It should focus on what users see, what they can do, what decisions they need to make, and how each product area feels.

---

# Open Decisions for Later

The following details are intentionally not finalized in this document:

- Exact subscription tiers.
- Exact credit values.
- Exact pricing.
- Exact list of all supported file formats.
- Exact list of every service category.
- Exact approval hierarchy for every company.
- Exact visual identity system.
- Final agency reveal rules after acceptance.
- Final export and sharing options.

The UI/UX should leave room for these decisions while still designing the main product experience clearly.

---
# UI/UX Clarifications: Output Actions and File Requirements

This section answers the current UI/UX questions about output selection, quantities, source files, and user notes.

## Current Output Actions

For the current MVP design, the Media Work output actions are:

1. **Reels**
2. **Social media posts**
3. **Images / photos**
4. **Articles**
5. **Presentations**
6. **Text summaries**

These are the only confirmed output actions for now.

Future formats can be added later, but the current UI should focus on these six actions and make them very clear.

## Can Users Select Multiple Outputs?

Yes. Users can select multiple output actions in one request.

However, users should not be able to select every action for every uploaded source.

The available actions should depend on the source file type.

Example:

- If the user uploads a video, they can request reels.
- If the user uploads audio only, they should not be able to request reels.
- If the user uploads a PDF only, they should not be able to request reels.

The UI should disable unavailable actions and explain why in simple language.

Example disabled state:

> Reels require a video upload.

## Source File Compatibility

The UI should guide users based on what they upload.

| Source uploaded | Reels | Social posts | Images/photos | Articles | Presentations | Text summaries |
|---|---|---|---|---|---|---|
| Video | Yes | Yes | Yes | Yes | Yes | Yes |
| Audio | No | Yes | Yes | Yes | Yes | Yes |
| PDF / document | No | Yes | Yes | Yes | Yes | Yes |
| Text notes only | No | Yes | Yes | Yes | Yes | Yes |

Notes:

- Reels require a video source because reels are short vertical video outputs.
- Audio can be used to generate written content, summaries, articles, posts, and presentation content.
- PDFs/documents can be used to generate written content, summaries, articles, posts, and presentation content.
- Audio can generate images/photos by using the transcript or extracted topics as visual direction.
- PDFs/documents can generate images/photos by using the document text, themes, or selected sections as visual direction.
- Text notes only can generate images/photos because the user can describe what they want visually.

## Quantity and Required Inputs Per Action

Each selected action should ask for a quantity or scope where relevant.

| Output action | Required user input | Optional user notes |
|---|---|---|
| Reels | Number of reels, preferred duration per reel, platform/aspect ratio if needed | Hook style, subtitle language, tone, moments to focus on, moments to avoid |
| Social media posts | Number of posts, language, channel if known | Tone, CTA, hashtags, audience, campaign angle |
| Images/photos | Number of images/photos, image style or purpose | Visual mood, colors, references, what to avoid, whether to include brand/logo |
| Articles | Number of articles or article length | Audience, tone, title direction, key points, SEO keywords if needed |
| Presentations | Number of slides or desired presentation length | Audience, purpose, format, language, speaker notes, visual style |
| Text summaries | Number of summaries or summary length | Bullet vs paragraph, language, executive summary vs detailed summary |

The UI should avoid one generic "quantity" field for all actions. Each card should ask for the fields that make sense for that output.

## Reels Quantity Rule

Yes, for reels the user should be able to choose how many reels they want.

The reels card should include:

- Number of reels.
- Preferred reel duration, such as 15, 30, 45, or 60 seconds.
- Subtitle language.
- Output ratio, usually vertical 9:16.
- Notes about the best moments or topics to focus on.

If the user did not upload a video, the reels card should be disabled.

## Output Card Behavior

Each output card should support:

- Checkbox or selection state.
- Enabled/disabled state based on uploaded source.
- Quantity or scope control.
- Short notes field or "advanced notes" drawer.
- Credit estimate placeholder if credits are shown at this step.
- Clear validation message if required input is missing.

Example:

If the user selects **Reels**, the UI should not continue until the user chooses the number of reels.

If the user selects **Images/photos**, the UI should ask how many images/photos are needed.

If the user selects **Presentations**, the UI should ask for slide count or presentation length.

## File Type Requirements for UX Design

The UI should communicate these requirements in the upload area.

| File type | UX requirement |
|---|---|
| Video | Show upload progress, duration, file name, preview thumbnail, and whether it can be used for reels |
| Audio | Show upload progress, duration, file name, and that it can be used for transcripts, posts, images/photos, articles, presentations, and summaries |
| PDF / document | Show upload progress, page count if available, file name, and that it can be used for images/photos, written outputs, and presentations |
| Text notes | Allow the user to start without uploading a file when they only want written content or AI-generated images |

The exact supported extensions and file-size limits are not final in this UI/UX brief. The design should leave space for backend validation messages such as:

- Unsupported file type.
- File too large.
- Video too long for current plan.
- PDF has too many pages for current plan.
- Audio duration exceeds current plan.

## Recommended Output Selection Flow

The recommended flow is:

1. User uploads a source file or starts with text notes.
2. Mowjaz detects the source type.
3. UI enables only compatible output actions.
4. User selects one or more compatible actions.
5. UI asks for quantity/scope per selected action.
6. User adds notes.
7. UI shows an estimate if credits are included at this step.
8. User confirms and starts generation.

This gives the user flexibility without allowing impossible requests.
