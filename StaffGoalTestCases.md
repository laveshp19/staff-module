# Staff Goal Module - Comprehensive Manual Test Cases

## Test Environment Setup
1. Execute StaffGoalDataReset.sql to clear existing data
2. Execute StaffGoalComprehensiveSampleData.sql to setup test data
3. Verify sample data is inserted correctly

## Test Case Workflow

### Phase 1: Rating Master Management

#### TC-001: Create Rating Masters
**API:** POST /api/StaffGoalRatingMaster/InsertNUpdateStaffGoalRatingMaster
**Objective:** Create multiple rating masters for different categories

**Test Data:**
`json
// Rating Master 1 - Performance
{
  \
staffGoalRatingMasterID\: 0,
  \ratingCategory\: \Performance\,
  \ratingValue\: 5,
  \rating\: \Excellent\,
  \description\: \Outstanding
performance
exceeding
expectations\,
  \campusID\: 1,
  \createdBy\: 1,
  \updatedBy\: 1
}

// Rating Master 2 - Performance
{
  \staffGoalRatingMasterID\: 0,
  \ratingCategory\: \Performance\,
  \ratingValue\: 4,
  \rating\: \Good\,
  \description\: \Good
performance
meeting
expectations\,
  \campusID\: 1,
  \createdBy\: 1,
  \updatedBy\: 1
}

// Rating Master 3 - Performance
{
  \staffGoalRatingMasterID\: 0,
  \ratingCategory\: \Performance\,
  \ratingValue\: 3,
  \rating\: \Average\,
  \description\: \Average
performance
needs
improvement\,
  \campusID\: 1,
  \createdBy\: 1,
  \updatedBy\: 1
}

// Rating Master 4 - Leadership
{
  \staffGoalRatingMasterID\: 0,
  \ratingCategory\: \Leadership\,
  \ratingValue\: 5,
  \rating\: \Transformational\,
  \description\: \Inspires
and
motivates
team
members\,
  \campusID\: 1,
  \createdBy\: 1,
  \updatedBy\: 1
}
`

**Expected Results:**
- All requests return HTTP 200
- Response contains IsSuccess: true and new ID
- Database shows 4 new rating masters

#### TC-002: Get All Rating Masters
**API:** GET /api/StaffGoalRatingMaster/GetAllStaffGoalRatingMaster
**Objective:** Retrieve all rating masters

**Test Parameters:**
- RatingCategory: (empty for all)

**Expected Results:**
- Returns all 4 rating masters
- Shows proper names from Staff table for CreatedBy/UpdatedBy
- Rating masters ordered by RatingValue

#### TC-003: Get Rating Masters by Category
**API:** GET /api/StaffGoalRatingMaster/GetAllStaffGoalRatingMaster
**Objective:** Filter rating masters by category

**Test Parameters:**
- RatingCategory: Performance

**Expected Results:**
- Returns only Performance category rating masters (3 records)
- Leadership rating master not included

#### TC-004: Update Rating Master
**API:** POST /api/StaffGoalRatingMaster/InsertNUpdateStaffGoalRatingMaster
**Objective:** Update existing rating master

**Test Data:**
`json
{
  \staffGoalRatingMasterID\: 1,
  \ratingCategory\: \Performance\,
  \ratingValue\: 5,
  \rating\: \Outstanding\,
  \description\: \Exceptional
performance
with
significant
impact\,
  \campusID\: 1,
  \createdBy\: 1,
  \updatedBy\: 1
}
`

**Expected Results:**
- Update successful
- Description changed in database

### Phase 2: Goal Settings Management

#### TC-005: Create Goal Settings
**API:** POST /api/StaffGoalSettings/InsertNUpdateStaffGoalSettings
**Objective:** Create goals for different staff members

**Test Data:**
`json
// Goal 1 - Lavesh's Performance Goal
{
  \goalID\: 0,
  \staffID\: 1,
  \goalAddedByStaffID\: 3,
  \goalType\: 0,
  \goalTitle\: \Improve
Code
Quality
and
Testing\,
  \duration\: \3
months\,
  \expectedDateOfCompletion\: \2026-04-20T00:00:00.000Z\,
  \motivationText\: \Focus
on
writing
clean
maintainable
code
and
comprehensive
unit
tests\,
  \staffObservationCategoryID\: 1,
  \subCategory\: \Technical
Skills\,
  \campusID\: 1,
  \isMailNotification\: true,
  \createdBy\: 3,
  \updatedBy\: 3
}

// Goal 2 - Rahul's Leadership Goal
{
  \goalID\: 0,
  \staffID\: 2,
  \goalAddedByStaffID\: 4,
  \goalType\: 1,
  \goalTitle\: \Lead
Team
Mentoring
Program\,
  \duration\: \6
months\,
  \expectedDateOfCompletion\: \2026-07-20T00:00:00.000Z\,
  \motivationText\: \Develop
leadership
skills
by
mentoring
junior
developers\,
  \staffObservationCategoryID\: 3,
  \subCategory\: \Leadership
Development\,
  \campusID\: 1,
  \isMailNotification\: true,
  \createdBy\: 4,
  \updatedBy\: 4
}

// Goal 3 - Priya's Professional Development Goal
{
  \goalID\: 0,
  \staffID\: 3,
  \goalAddedByStaffID\: 5,
  \goalType\: 0,
  \goalTitle\: \Complete
Advanced
Project
Management
Certification\,
  \duration\: \4
months\,
  \expectedDateOfCompletion\: \2026-05-20T00:00:00.000Z\,
  \motivationText\: \Enhance
project
management
skills
for
better
team
coordination\,
  \staffObservationCategoryID\: 2,
  \subCategory\: \Certification\,
  \campusID\: 1,
  \isMailNotification\: true,
  \createdBy\: 5,
  \updatedBy\: 5
}
`

**Expected Results:**
- All goals created successfully
- Proper validation of staff existence
- Future date validation for completion

#### TC-006: Get All Goal Settings
**API:** GET /api/StaffGoalSettings/GetStaffGoalSettings
**Objective:** Retrieve goals with various filters

**Test Parameters:**
- CampusID: 1 (required)

**Expected Results:**
- Returns all 3 goals
- Shows proper staff names and goal status
- Evidence/Message/Review/Action counts are 0 initially

#### TC-007: Get Goals by Staff ID
**API:** GET /api/StaffGoalSettings/GetStaffGoalSettings
**Objective:** Filter goals by specific staff

**Test Parameters:**
- StaffID: 1
- CampusID: 1

**Expected Results:**
- Returns only Lavesh's goal
- Other staff goals not included

#### TC-008: Get Goal by ID
**API:** GET /api/StaffGoalSettings/GetStaffGoalSettingsByID
**Objective:** Get detailed goal information

**Test Parameters:**
- GoalID: 1

**Expected Results:**
- Returns complete goal details
- Shows action plan, comments, evidence, ratings arrays (initially empty)

### Phase 3: Action Plan Management

#### TC-009: Add Action Plans
**API:** POST /api/StaffGoalActionPlan/InsertNUpdateStaffGoalActionPlan
**Objective:** Add action plans to goals

**Test Data:**
`json
// Action Plan for Goal 1
{
  \actionPlanID\: 0,
  \goalID\: 1,
  \actionPlan\: \1.
Complete
code
review
training
within
2
weeks\\n2.
Implement
TDD
practices
in
daily
work\\n3.
Achieve
80%+
code
coverage
in
all
new
features\\n4.
Participate
in
peer
code
reviews
weekly\,
  \campusID\: 1,
  \createdBy\: 3,
  \updatedBy\: 3
}

// Action Plan for Goal 2
{
  \actionPlanID\: 0,
  \goalID\: 2,
  \actionPlan\: \1.
Identify
2
junior
developers
for
mentoring\\n2.
Create
monthly
mentoring
schedule\\n3.
Conduct
weekly
1-on-1
sessions\\n4.
Track
mentee
progress
and
provide
feedback\,
  \campusID\: 1,
  \createdBy\: 4,
  \updatedBy\: 4
}
`

**Expected Results:**
- Action plans created successfully
- Goal settings now show ActionCount: 1

#### TC-010: Get Action Plans by Goal ID
**API:** GET /api/StaffGoalActionPlan/GetStaffGoalActionPlanByGoalID
**Objective:** Retrieve action plans for specific goal

**Test Parameters:**
- GoalID: 1

**Expected Results:**
- Returns action plan details
- Shows proper created/updated by names

#### TC-011: Update Action Plan
**API:** POST /api/StaffGoalActionPlan/InsertNUpdateStaffGoalActionPlan
**Objective:** Modify existing action plan

**Test Data:**
`json
{
  \actionPlanID\: 1,
  \goalID\: 1,
  \actionPlan\: \1.
Complete
code
review
training
within
2
weeks\\n2.
Implement
TDD
practices
in
daily
work\\n3.
Achieve
85%+
code
coverage
in
all
new
features\\n4.
Participate
in
peer
code
reviews
weekly\\n5.
Mentor
junior
developers
on
best
practices\,
  \campusID\: 1,
  \createdBy\: 3,
  \updatedBy\: 3
}
`

**Expected Results:**
- Action plan updated with additional step
- UpdatedDate changed

### Phase 4: Evidence Management

#### TC-012: Add Evidence
**API:** POST /api/StaffGoalEvidence/InsertNUpdateStaffGoalEvidence
**Objective:** Add evidence to goals

**Test Data:**
`json
// Evidence 1 for Goal 1
{
  \goalEvidenceID\: 0,
  \goalID\: 1,
  \imageName\: \code_review_certificate.pdf\,
  \isURL\: false,
  \imageType\: \application/pdf\,
  \imageSize\: \245760\,
  \imageNewName\: \cert_001_20260120.pdf\,
  \evidenceAddedByID\: 1,
  \evidence\: \Completed
Code
Review
Training
Certificate\,
  \evidenceDateTime\: \2026-01-15T10:00:00.000Z\,
  \description\: \Successfully
completed
advanced
code
review
training\,
  \campusID\: 1,
  \createdBy\: 1,
  \updatedBy\: 1
}

// Evidence 2 for Goal 1
{
  \goalEvidenceID\: 0,
  \goalID\: 1,
  \imageName\: \unit_tests_screenshot.png\,
  \isURL\: false,
  \imageType\: \image/png\,
  \imageSize\: \512000\,
  \imageNewName\: \test_coverage_001_20260120.png\,
  \evidenceAddedByID\: 1,
  \evidence\: \Unit
Test
Coverage
Report\,
  \evidenceDateTime\: \2026-01-18T14:30:00.000Z\,
  \description\: \Achieved
82%
code
coverage
in
recent
feature
development\,
  \campusID\: 1,
  \createdBy\: 1,
  \updatedBy\: 1
}

// Evidence for Goal 2
{
  \goalEvidenceID\: 0,
  \goalID\: 2,
  \evidenceAddedByID\: 2,
  \evidence\: \Mentoring
Session
Notes\,
  \evidenceDateTime\: \2026-01-16T11:00:00.000Z\,
  \description\: \First
mentoring
session
with
junior
developer
completed\,
  \campusID\: 1,
  \createdBy\: 2,
  \updatedBy\: 2
}
`

**Expected Results:**
- Evidence added successfully
- Goal settings show EvidenceCount: 2 for Goal 1, 1 for Goal 2

#### TC-013: Get Evidence by Goal ID
**API:** GET /api/StaffGoalEvidence/GetStaffGoalEvidenceByGoalID
**Objective:** Retrieve evidence for specific goal

**Test Parameters:**
- GoalID: 1

**Expected Results:**
- Returns 2 evidence records
- Shows proper evidence added by names
- Ordered by creation date descending

### Phase 5: Comment Management

#### TC-014: Add Comments
**API:** POST /api/StaffGoalComment/InsertNUpdateStaffGoalComment
**Objective:** Add comments to goals

**Test Data:**
`json
// Comment 1 on Goal 1
{
  \goalMessageID\: 0,
  \goalID\: 1,
  \messageByStaffID\: 3,
  \dateOfMessage\: \2026-01-17T09:00:00.000Z\,
  \message\: \Great
progress
on
the
code
quality
initiative!
The
unit
tests
look
comprehensive.\,
  \isClosed\: false,
  \isReOpen\: false,
  \campusID\: 1,
  \createdBy\: 3,
  \updatedBy\: 3
}

// Comment 2 on Goal 1
{
  \goalMessageID\: 0,
  \goalID\: 1,
  \messageByStaffID\: 1,
  \dateOfMessage\: \2026-01-17T10:30:00.000Z\,
  \message\: \Thank
you!
Working
on
improving
the
code
coverage
further.\,
  \isClosed\: false,
  \isReOpen\: false,
  \campusID\: 1,
  \createdBy\: 1,
  \updatedBy\: 1
}

// Comment on Goal 2
{
  \goalMessageID\: 0,
  \goalID\: 2,
  \messageByStaffID\: 4,
  \dateOfMessage\: \2026-01-16T16:00:00.000Z\,
  \message\: \Excellent
initiative!
Mentoring
programs
are
crucial
for
team
development.\,
  \isClosed\: false,
  \isReOpen\: false,
  \campusID\: 1,
  \createdBy\: 4,
  \updatedBy\: 4
}
`

**Expected Results:**
- Comments added successfully
- Goal settings show MessageCount: 2 for Goal 1, 1 for Goal 2

#### TC-015: Get Comments by Goal ID
**API:** GET /api/StaffGoalComment/GetStaffGoalCommentByGoalID
**Objective:** Retrieve comments for specific goal

**Test Parameters:**
- GoalID: 1

**Expected Results:**
- Returns 2 comment records
- Shows proper message by staff names
- Ordered by creation date descending

### Phase 6: Rating Management

#### TC-016: Add Ratings
**API:** POST /api/StaffGoalRating/InsertNUpdateStaffGoalRating
**Objective:** Add performance ratings to goals

**Test Data:**
`json
// Rating for Goal 1
{
  \goalRatingID\: 0,
  \goalID\: 1,
  \ratingByStaffID\: 3,
  \ratingGivenBy\: \Priya
Patel\,
  \staffGoalRatingMasterID\: 1,
  \dateofRating\: \2026-01-19T15:00:00.000Z\,
  \campusID\: 1,
  \createdBy\: 3,
  \updatedBy\: 3
}

// Rating for Goal 2
{
  \goalRatingID\: 0,
  \goalID\: 2,
  \ratingByStaffID\: 4,
  \ratingGivenBy\: \Amit
Kumar\,
  \staffGoalRatingMasterID\: 4,
  \dateofRating\: \2026-01-19T16:00:00.000Z\,
  \campusID\: 1,
  \createdBy\: 4,
  \updatedBy\: 4
}
`

**Expected Results:**
- Ratings added successfully
- Goal settings show ReviewCount: 1 for both goals
- Latest rating shows in EffortGrade fields

#### TC-017: Get Ratings by Goal ID
**API:** GET /api/StaffGoalRating/GetStaffGoalRatingByGoalID
**Objective:** Retrieve ratings for specific goal

**Test Parameters:**
- GoalID: 1

**Expected Results:**
- Returns rating details
- Shows rating master information (Excellent, Outstanding performance...)
- Shows proper rating by staff name

### Phase 7: Update Operations

#### TC-018: Update Goal Settings
**API:** POST /api/StaffGoalSettings/InsertNUpdateStaffGoalSettings
**Objective:** Modify existing goal

**Test Data:**
`json
{
  \goalID\: 1,
  \staffID\: 1,
  \goalAddedByStaffID\: 3,
  \goalType\: 0,
  \goalTitle\: \Improve
Code
Quality
Testing
and
Documentation\,
  \duration\: \4
months\,
  \expectedDateOfCompletion\: \2026-05-20T00:00:00.000Z\,
  \motivationText\: \Focus
on
writing
clean
maintainable
code
comprehensive
unit
tests
and
clear
documentation\,
  \staffObservationCategoryID\: 1,
  \subCategory\: \Technical
Skills\,
  \campusID\: 1,
  \isMailNotification\: true,
  \createdBy\: 3,
  \updatedBy\: 3
}
`

**Expected Results:**
- Goal updated successfully
- DateOfGoalLastUpdated changed
- Title and duration modified

### Phase 8: Delete Operations

#### TC-019: Delete Evidence
**API:** DELETE /api/StaffGoalEvidence/DeleteStaffGoalEvidenceByID
**Objective:** Remove evidence

**Test Parameters:**
- GoalEvidenceID: 2
- UpdatedBy: 1

**Expected Results:**
- Evidence deleted successfully
- Goal settings show EvidenceCount: 1 for Goal 1

#### TC-020: Delete Comment
**API:** DELETE /api/StaffGoalComment/DeleteStaffGoalCommentByID
**Objective:** Remove comment

**Test Parameters:**
- GoalMessageID: 2
- UpdatedBy: 1

**Expected Results:**
- Comment deleted successfully
- Goal settings show MessageCount: 1 for Goal 1

#### TC-021: Delete Rating
**API:** DELETE /api/StaffGoalRating/DeleteStaffGoalRatingByID
**Objective:** Remove rating

**Test Parameters:**
- GoalRatingID: 1
- UpdatedBy: 3

**Expected Results:**
- Rating deleted successfully
- Goal settings show ReviewCount: 0 for Goal 1

#### TC-022: Delete Action Plan
**API:** DELETE /api/StaffGoalActionPlan/DeleteStaffGoalActionPlanByID
**Objective:** Remove action plan

**Test Parameters:**
- ActionPlanID: 1
- UpdatedBy: 3

**Expected Results:**
- Action plan deleted successfully
- Goal settings show ActionCount: 0 for Goal 1

#### TC-023: Delete Goal
**API:** DELETE /api/StaffGoalSettings/DeleteStaffGoalSettingsByID
**Objective:** Remove entire goal

**Test Parameters:**
- GoalID: 1
- UpdatedBy: 3

**Expected Results:**
- Goal deleted successfully
- Goal no longer appears in listings

### Phase 9: Error Validation Testing

#### TC-024: Invalid Staff ID Validation
**API:** POST /api/StaffGoalSettings/InsertNUpdateStaffGoalSettings
**Objective:** Test validation for non-existent staff

**Test Data:**
`json
{
  \goalID\: 0,
  \staffID\: 999,
  \goalAddedByStaffID\: 3,
  \goalType\: 0,
  \goalTitle\: \Test
Goal\,
  \expectedDateOfCompletion\: \2026-04-20T00:00:00.000Z\,
  \campusID\: 1,
  \createdBy\: 3,
  \updatedBy\: 3
}
`

**Expected Results:**
- Request fails with validation error
- Error message: 'Invalid StaffID: Staff not found'

#### TC-025: Past Date Validation
**API:** POST /api/StaffGoalSettings/InsertNUpdateStaffGoalSettings
**Objective:** Test validation for past completion dates

**Test Data:**
`json
{
  \goalID\: 0,
  \staffID\: 1,
  \goalAddedByStaffID\: 3,
  \goalType\: 0,
  \goalTitle\: \Test
Goal\,
  \expectedDateOfCompletion\: \2020-01-01T00:00:00.000Z\,
  \campusID\: 1,
  \createdBy\: 3,
  \updatedBy\: 3
}
`

**Expected Results:**
- Request fails with validation error
- Error message: 'ExpectedDateOfCompletion cannot be in the past'

#### TC-026: Invalid Goal ID
**API:** GET /api/StaffGoalSettings/GetStaffGoalSettingsByID
**Objective:** Test with non-existent goal ID

**Test Parameters:**
- GoalID: 999

**Expected Results:**
- Returns empty result or appropriate not found message

### Phase 10: Bulk Operations Testing

#### TC-027: Create Multiple Goals
**API:** POST /api/StaffGoalSettings/InsertNUpdateStaffGoalSettings
**Objective:** Create goals for all staff members

**Test Data:** Create goals for Staff IDs 1, 2, 3, 4, 5, 6 with different categories and completion dates

**Expected Results:**
- All goals created successfully
- Various goal types and categories represented

#### TC-028: Bulk Evidence Addition
**API:** POST /api/StaffGoalEvidence/InsertNUpdateStaffGoalEvidence
**Objective:** Add multiple evidence items to different goals

**Test Data:** Add 2-3 evidence items per goal with different types (documents, images, text)

**Expected Results:**
- All evidence added successfully
- Proper file type handling and metadata storage

#### TC-029: Comprehensive Goal View
**API:** GET /api/StaffGoalSettings/GetStaffGoalSettingsByID
**Objective:** View complete goal with all related data

**Test Parameters:**
- GoalID: [Any goal with complete data]

**Expected Results:**
- Returns goal with action plan, comments, evidence, and ratings
- All related data properly linked and displayed
- Proper staff names shown for all relationships

## Test Completion Checklist

- [ ] Sample data setup completed
- [ ] All CRUD operations tested
- [ ] Validation rules verified
- [ ] Error handling confirmed
- [ ] Bulk operations successful
- [ ] Data integrity maintained
- [ ] Performance acceptable
- [ ] All APIs return expected responses

## Expected Test Results Summary

- **Total Goals Created:** 6+ (3 initial + 3 additional)
- **Total Rating Masters:** 4
- **Total Evidence Items:** 6+
- **Total Comments:** 3+
- **Total Ratings:** 2+
- **Total Action Plans:** 2+
- **All validations working:** Staff existence, date validations, foreign key checks
- **All relationships maintained:** Proper linking between goals and related entities
