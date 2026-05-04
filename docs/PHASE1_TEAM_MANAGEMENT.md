# Phase 1: Core Team Management

**Branch:** `feature/taskflow-core`  
**Commits:** 22  
**Deliverable:** Full Team CRUD Operations with Member Management  
**Test Coverage:** 60%+  
**Focus:** Team Management Business Rules from CQRS Pattern section

---

## Đồng bộ kiến trúc template (NestJS / Clean Architecture)

Kế hoạch dưới đây phải bám **đúng layer và convention** của repo hiện tại (không dùng `TaskflowModule`/`TeamService` ở application layer như một “service nghiệp vụ” chính).

| Layer | Đường dẫn / pattern trong template |
|--------|-------------------------------------|
| **Domain** | `src/core/entities/`, `src/core/value-objects/`, `src/core/repositories/*.repository.interface.ts`, `src/core/services/` (ví dụ `UserService` — logic nghiệp vụ aggregate tại đây) |
| **Application (CQRS)** | `src/application/commands/<feature>/`, `src/application/queries/<feature>/`, `src/application/mappers/`, `src/application/dtos/requests|responses|types/` |
| **Infrastructure** | `src/infrastructure/repositories/` (Prisma), `prisma/schema/*.prisma` + migration trong `prisma/migrations/` |
| **Presentation** | `src/presentation/modules/<feature>/` (`*.controller.ts`, `*.module.ts`), `CommandBus` / `QueryBus`, `@CurrentUser() user: IJwtPayload` |
| **DI repository** | Symbol trong `src/shared/constants/tokens.ts` (ví dụ `USER_REPOSITORY`) + `@Inject(TEAM_REPOSITORY)` trong handler |

**Đặt tên DTO (class-validator):** template dùng `CreateXRequest`, `UpdateXRequest`, `XResponse` / `XDetailResponse` (export qua `@application/dtos`), **không** dùng hậu tố `*Dto` trong tên class.

**Command / Query:** một file chứa class `XCommand` / `XQuery` và `XCommandHandler` / `XQueryHandler` cùng cặp (giống `update-user.command.ts`, `get-user.query.ts`).

**Đăng ký module:** `TeamsModule` trong `presentation/modules/teams/teams.module.ts` — `imports: [CqrsModule, PrismaModule, CoreModule]`, khai báo providers: repository bindings, `TeamService` (core), danh sách command/query handlers; `AppModule` **imports** `TeamsModule`.

**Domain events:** template hiện **chưa** có `EventBus` / `@EventsHandler` cho domain events. User Story 9 có thể: (A) ghi audit **trực tiếp** trong command handler sau khi `TeamService` thành công, hoặc (B) bổ sung `EventBus` NestJS CQRS — chọn một hướng và giữ nhất quán.

---

## Bảo mật & phân quyền (bắt buộc chỉnh theo template)

**Global (template có sẵn):**

- `JwtAuthGuard` là **APP_GUARD** — mọi route mặc định cần JWT trừ khi gắn `@Public()`.
- `PermissionsGuard` + decorator `RequiresResourceAction(ResourceType, ActionType)` map sang permission dạng `resource:action` và kiểm tra qua `UserAuthorizationService.canAccessResource` (global RBAC theo role/permission trong DB).
- `ResourceType` / `ActionType` nằm tại `src/core/value-objects/resource-action.vo.ts` — nếu cần gate toàn cục (ví dụ `team:create`), phải **thêm** `TEAM` (hoặc resource tương đương) vào enum và **seed** permission tương ứng trong `prisma/seed.ts`.

**Team-scoped (owner / admin / member / viewer):**

- **Không** dùng `@HasPermission('team_admin')` — decorator này **không tồn tại** trong template.
- Quyền “chỉ admin team”, “chỉ owner”, “chỉ thành viên mới xem được” phải được **enforce trong `TeamService` và/hoặc command/query handler**: luôn truyền `actorUserId` từ JWT (`IJwtPayload.sub`), load team/membership từ DB, rồi kiểm tra vai trò trên aggregate.
- **Chống IDOR:** mọi `GET/PUT/DELETE .../teams/:id` và `.../members/...` phải xác minh người gọi **là thành viên** (và đủ quyền vai trò) trước khi trả dữ liệu hoặc ghi thay đổi — không tin tưởng chỉ vào `:id` trên URL.
- **Thêm thành viên:** validate user được mời tồn tại; không dùng `userId` từ body để “giả mạo” người thực hiện — người thực hiện luôn lấy từ `@CurrentUser()`.

**Gợi ý tách trách nhiệm:**

- Endpoint chỉ cần “đã đăng nhập + là member”: controller có `@UseGuards(PermissionsGuard)` nhưng **không** gắn `RequiresResourceAction` nếu không có permission global; toàn bộ kiểm tra membership/role trong handler/service.
- Endpoint muốn khóa thêm bằng global RBAC: thêm `RequiresResourceAction` **và vẫn** kiểm tra membership trong handler (hai lớp).

---

## Phase 1 User Stories & Atomic Commits Checklist

### User Story 1: Create Team ✅

**Business Rule:** Owner becomes admin automatically, validate name 3-255 chars

#### Commits Checklist:

- [ ] **Database & Migration**
  - [ ] `feat(db): add teams table schema with uuid, name, description, owner_id, timestamps`
  - [ ] `feat(db): Prisma migrate — migration tên theo timestamp (create teams)`

- [ ] **Value Objects**
  - [ ] `feat(taskflow): create TeamName value object with validation (3-255 chars)`
  - [ ] `feat(taskflow): create MemberRole value object enum (admin|member|viewer)`

- [ ] **Domain Entity & Service**
  - [ ] `feat(taskflow): create Team aggregate entity with business methods`
    - Constructor, factory method, getters
    - Add member with role validation
    - (Tuỳ chọn) domain events — nếu chưa có EventBus, ghi audit/ghi log trong handler sau bước tạo team
  - [ ] `feat(taskflow): create TeamService in @core/services with create-team use cases`
    - Handler CQRS gọi `TeamService`, không đặt logic nghiệp vụ chính trong controller

- [ ] **Repository**
  - [ ] `feat(taskflow): create ITeamRepository in @core/repositories`
  - [ ] `feat(taskflow): implement TeamRepository in @infrastructure/repositories`
    - Binding qua symbol `TEAM_REPOSITORY` trong `tokens.ts`
    - save(team), findById(id), findByName(name)

- [ ] **CQRS Handler**
  - [ ] `feat(taskflow): create CreateTeamCommand & CreateTeamCommandHandler`
    - Gọi `TeamService`, kiểm tra actor từ JWT; log activity (hoặc event) theo hướng đã chọn
    - Return type: DTO response export từ `@application/dtos` (ví dụ `TeamResponse`)

- [ ] **Controller & Module**
  - [ ] `feat(taskflow): create TeamsController POST /teams` — `@UseGuards(PermissionsGuard)`, `@ApiBearerAuth`, `@CurrentUser()` truyền `sub` vào command/query
  - [ ] `feat(taskflow): register TeamsModule` (providers: `TeamService`, repos, handlers) và import vào `AppModule`

**Postman Test:**
```
POST /teams
{
  "name": "Development Team",
  "description": "Main dev team"
}

Expected: 201 with team data + owner as admin
```

---

### User Story 2: Get All Teams (List View) ✅

**Business Rule:** Only show teams where user is member

#### Commits Checklist:

- [ ] **Query Handler**
  - [ ] `feat(taskflow): create GetTeamsQuery & GetTeamsQueryHandler`
    - Load teams where userId is member
    - Include member count, owner info
    - Pagination support

- [ ] **DTO & Mapper**
  - [ ] `feat(taskflow): create list response + pagination types/DTOs` (đặt tên theo convention `*Response`, không bắt buộc hậu tố `Dto`)
  - [ ] `feat(taskflow): create TeamMapper.toListResponse()`

- [ ] **Controller**
  - [ ] `feat(taskflow): add GET /teams` — `@UseGuards(PermissionsGuard)`; filter theo `actorUserId` trong query handler (chỉ team user là member)
    - Query params: page (default 1), limit (default 20)
    - Return paginated list with member info

**Postman Test:**
```
GET /teams?page=1&limit=20

Expected: 200 with teams array, pagination metadata
```

---

### User Story 3: Get Team Details ✅

**Business Rule:** Show full team info, members, and member roles

#### Commits Checklist:

- [ ] **Database**
  - [ ] `feat(db): add TeamMember (junction) trong Prisma schema` — cột FK tới `Team` / `User`, `role`, `joinedAt`; unique `(teamId, userId)`
  - [ ] `feat(db): create indexes @@index([teamId]), @@index([userId])` (tên migration theo timestamp thực tế)

- [ ] **Entity Enhancement**
  - [ ] `refactor(taskflow): extend Team entity with members array loading`

- [ ] **Repository**
  - [ ] `feat(taskflow): add findByIdWithMembers() to TeamRepository`
  - [ ] `feat(taskflow): create ITeamMemberRepository interface`
  - [ ] `feat(taskflow): implement TeamMemberRepository (Prisma adapter)`
    - findByTeamId(teamId), findByUserId(userId)

- [ ] **Query Handler**
  - [ ] `feat(taskflow): create GetTeamDetailsQuery & handler`
    - Load team + all members with roles
    - Include join dates

- [ ] **DTO & Mapper**
  - [ ] `feat(taskflow): create TeamDetailResponse` (và type member trong `responses/team/`)
  - [ ] `feat(taskflow): extend TeamMapper with toDetailedResponse()`

- [ ] **Controller**
  - [ ] `feat(taskflow): add GET /teams/:id` — handler chỉ trả team nếu `actorUserId` là member (chống IDOR)

**Postman Test:**
```
GET /teams/{teamId}

Expected: 200 with team + members array with roles
```

---

### User Story 4: Update Team ✅

**Business Rule:** Only admin can update, validate name, log changes

#### Commits Checklist:

- [ ] **Command Handler**
  - [ ] `feat(taskflow): create UpdateTeamCommand & handler`
    - **Bảo mật:** trong `TeamService` hoặc handler — chỉ cho phép nếu `actorUserId` là **team admin** (hoặc owner nếu business rule gộp quyền sửa)
    - Validate bằng value object `TeamName`
    - Activity / event theo hướng US9

- [ ] **Controller**
  - [ ] `feat(taskflow): add PUT /teams/:id` — `@UseGuards(PermissionsGuard)`; **không** dùng `@HasPermission`
    - Tuỳ policy: có thể thêm `RequiresResourceAction(ResourceType.TEAM, ActionType.UPDATE)` **chỉ khi** đã thêm `TEAM` vào enum + seed permission `team:update`; vẫn bắt buộc kiểm tra **membership + team role** trong handler

- [ ] **DTO**
  - [ ] `feat(taskflow): create UpdateTeamRequest`, `TeamResponse` (hoặc `TeamDetailResponse`)

**Postman Test:**
```
PUT /teams/{teamId}
{
  "name": "Updated Team Name",
  "description": "New description"
}

Expected: 200 with updated team
```

---

### User Story 5: Delete Team (Soft Delete) ✅

**Business Rule:** Only owner can delete, soft delete, archive all tasks, preserve history

#### Commits Checklist:

- [ ] **Database**
  - [ ] `feat(db): add deletedAt TIMESTAMP column to teams table`
  - [ ] `feat(db): Prisma migrate — add deletedAt / soft delete cho Team`

- [ ] **Entity Enhancement**
  - [ ] `refactor(taskflow): add softDelete() method to Team entity`

- [ ] **Repository**
  - [ ] `feat(taskflow): add delete(teamId) to TeamRepository`
    - Soft delete implementation with deletedAt timestamp

- [ ] **Command Handler**
  - [ ] `feat(taskflow): create DeleteTeamCommand & handler`
    - **Bảo mật:** chỉ **owner** (so khớp `ownerId` với `actorUserId` từ JWT)
    - Activity / event; Phase 2: archive tasks

- [ ] **Controller**
  - [ ] `feat(taskflow): add DELETE /teams/:id endpoint to TeamsController`

**Postman Test:**
```
DELETE /teams/{teamId}

Expected: 204 No Content
Verify: Team query returns 404 or filters soft-deleted
```

---

### User Story 6: Add Team Member ✅

**Business Rule:** Member not already in team, role validation (admin|member|viewer), notify member

#### Commits Checklist:

- [ ] **Command Handler**
  - [ ] `feat(taskflow): create AddTeamMemberCommand & handler`
    - Validation: member not already in team
    - Role validation using MemberRole value object
    - Publish TeamMemberAddedEvent
    - Note: Email notification in Phase 3

- [ ] **Service Enhancement**
  - [ ] `refactor(taskflow): add addMember() business logic to Team entity`
    - Check constraints before adding

- [ ] **Repository**
  - [ ] `feat(taskflow): add addMember(teamId, userId, role) to TeamMemberRepository`

- [ ] **Controller**
  - [ ] `feat(taskflow): add POST /teams/:id/members`
    - **Bảo mật:** team admin (hoặc owner) — enforce trong handler/service, không dựa vào permission string giả định

- [ ] **DTO**
  - [ ] `feat(taskflow): create AddTeamMemberRequest`, `AddTeamMemberResponse` (hoặc tái sử dụng response member chung)

**Postman Test:**
```
POST /teams/{teamId}/members
{
  "userId": "user-uuid",
  "role": "member"
}

Expected: 201 with member data + joinedAt
Error: 409 if user already member
```

---

### User Story 7: Remove Team Member ✅

**Business Rule:** Only admin can remove, cannot remove owner, notify member

#### Commits Checklist:

- [ ] **Command Handler**
  - [ ] `feat(taskflow): create RemoveTeamMemberCommand & handler`
    - **Bảo mật:** team admin; không xóa owner
    - Phase 3: email notification

- [ ] **Service Enhancement**
  - [ ] `refactor(taskflow): add removeMember() business logic to Team entity`

- [ ] **Repository**
  - [ ] `feat(taskflow): add removeMember(teamId, userId) to TeamMemberRepository`

- [ ] **Controller**
  - [ ] `feat(taskflow): add DELETE /teams/:id/members/:userId endpoint`
    - Permission: team admin only

**Postman Test:**
```
DELETE /teams/{teamId}/members/{userId}

Expected: 204 No Content
Error: 403 if not admin
Error: 409 if trying to remove owner
```

---

### User Story 8: List Team Members ✅

**Business Rule:** Show all members with roles and join dates

#### Commits Checklist:

- [ ] **Query Handler**
  - [ ] `feat(taskflow): create GetTeamMembersQuery & handler`
    - Load all members with roles, joinedAt, isOwner flag
    - Pagination support

- [ ] **Controller**
  - [ ] `feat(taskflow): add GET /teams/:id/members`
    - Query params: page, limit
    - **Bảo mật:** chỉ thành viên team mới được list

**Postman Test:**
```
GET /teams/{teamId}/members?page=1

Expected: 200 with members array, each with role + joinedAt
```

---

### User Story 9: Activity Tracking ✅

**Business Rule:** Log all team changes for audit trail

#### Commits Checklist:

- [ ] **Database**
  - [ ] `feat(db): add team_activities table (id, teamId, userId, action, entityType, entityId, changes, createdAt)`
  - [ ] `feat(db): Prisma migrate — create team_activities (hoặc tên model Prisma tương đương)`

- [ ] **Entity**
  - [ ] `feat(taskflow): create Activity domain entity`

- [ ] **Repository**
  - [ ] `feat(taskflow): create IActivityRepository interface`
  - [ ] `feat(taskflow): implement ActivityRepository (Prisma adapter)`

- [ ] **Service**
  - [ ] `feat(taskflow): create ActivityTrackingService`
    - logActivity(teamId, userId, action, entityType, changes)

- [ ] **Event / orchestration**
  - [ ] Nếu dùng CQRS `EventBus`: `TeamEventActivityHandler` subscribe các event team
  - [ ] Nếu không dùng EventBus: gọi `ActivityTrackingService` (hoặc port tương đương) **từ từng command handler** sau khi thao tác thành công — tương đương functionally với handler trên

- [ ] **Query Handler**
  - [ ] `feat(taskflow): create GetTeamActivitiesQuery & handler`

- [ ] **Controller**
  - [ ] `feat(taskflow): add GET /teams/:id/activities`
    - **Bảo mật:** chỉ thành viên (hoặc chỉ admin team — ghi rõ rule trong code); chống lộ audit cho user ngoài team

**Postman Test:**
```
GET /teams/{teamId}/activities

Expected: 200 with activity feed (created, updated, member_added, etc)
```

---

## Phase 1 Summary

| Component | Status | Commits |
|-----------|--------|---------|
| **US1: Create Team** | ✅ | 6 |
| **US2: Get Teams (List)** | ✅ | 3 |
| **US3: Get Team Details** | ✅ | 7 |
| **US4: Update Team** | ✅ | 3 |
| **US5: Delete Team** | ✅ | 4 |
| **US6: Add Member** | ✅ | 5 |
| **US7: Remove Member** | ✅ | 4 |
| **US8: List Members** | ✅ | 2 |
| **US9: Activity Tracking** | ✅ | 8 |
| **TOTAL** | **✅** | **42 commits** |

> **Note:** Adjust commit count based on your actual implementation. Some commits can be combined if they're tightly related.

---

## Implementation Order

```
PHASE 1 IMPLEMENTATION FLOW:
┌─────────────────────────────────┐
│ 1. Database Schemas & Migrations│
└──────────────┬──────────────────┘
               ↓
┌─────────────────────────────────┐
│ 2. Value Objects & Entities     │
└──────────────┬──────────────────┘
               ↓
┌─────────────────────────────────┐
│ 3. Repository Interfaces & Impl │
└──────────────┬──────────────────┘
               ↓
┌─────────────────────────────────┐
│ 4. Domain Services (@core)      │
└──────────────┬──────────────────┘
               ↓
┌─────────────────────────────────┐
│ 5. Commands/Queries & Handlers  │
└──────────────┬──────────────────┘
               ↓
┌─────────────────────────────────┐
│ 6. DTOs & Mappers              │
└──────────────┬──────────────────┘
               ↓
┌─────────────────────────────────┐
│ 7. Controllers                   │
└──────────────┬──────────────────┘
               ↓
┌─────────────────────────────────┐
│ 8. Module Registration & Events │
└─────────────────────────────────┘
```

---

## Git Workflow for Phase 1

```bash
# Start Phase 1
git checkout develop
git pull origin develop
git checkout -b feature/taskflow-core

# After each User Story completion:
git add .
git commit -m "feat(taskflow): complete US1 - Create Team"
# ... test with Postman, verify checklist
# ... repeat for each US

# After all 9 USs completed:
git push origin feature/taskflow-core

# Create PR for review
# After approval & merge:
git checkout develop
git pull origin develop
git checkout -b feature/taskflow-projects
# Start Phase 2...
```

---

## Success Criteria for Phase 1

- ✅ All 9 User Stories implemented
- ✅ All Postman tests passing
- ✅ Activity tracking working for all team operations
- ✅ 60%+ test coverage (unit + integration)
- ✅ Code review approved
- ✅ No build warnings
- ✅ Ready for Phase 2: Projects Management
- ✅ Mọi endpoint team có kiểm tra **membership / team role** (không IDOR); decorator phân quyền đúng với template (`PermissionsGuard`, `RequiresResourceAction`, `@Public` khi cần)
