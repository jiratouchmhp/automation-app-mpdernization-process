# Parity test patterns

Skeletons for each item type. Adapt names to the actual modern artifacts. The
goal is to assert the **documented legacy behavior** from the registry, not to
re-assert whatever the new code happens to do.

## Business rule — xUnit (.NET 10)

```csharp
// Parity_BR_014_TafStatusTransition
[Theory]
[InlineData("Created", "Submitted", true)]
[InlineData("Submitted", "InRecommendation", true)]
[InlineData("Approved", "Created", false)]   // illegal transition from legacy state machine
public void TafStatusTransition_MatchesLegacy(string from, string to, bool allowed)
{
    var result = _workflow.CanTransition(Status.Parse(from), Status.Parse(to));
    Assert.Equal(allowed, result);
}
```

Assert **every** legal and illegal transition enumerated in the `BR` record.

## Authorization rule — xUnit

```csharp
// Parity_BR_022_CoordinatorVisibility
[Theory]
[InlineData("User", false)]
[InlineData("Agency_Travel_Coordinator", true)]
[InlineData("Administrator", true)]
public async Task CoordinatorQueue_VisibleToRole(string role, bool canSee)
{
    var client = _factory.WithRole(role).CreateClient();
    var resp = await client.GetAsync("/api/applications/coordinator-queue");
    Assert.Equal(canSee ? HttpStatusCode.OK : HttpStatusCode.Forbidden, resp.StatusCode);
}
```

## Feature (API) — xUnit + WebApplicationFactory

```csharp
// Parity_FEAT_003_SubmitTravelApplication
[Fact]
public async Task Submit_TransitionsToSubmitted_AndSendsNotification()
{
    var client = _factory.CreateClient();
    var draft = TestData.DraftApplication();         // shape from DO record
    var created = await client.PostAsJsonAsync("/api/applications", draft);
    var id = (await created.Content.ReadFromJsonAsync<AppRef>())!.Id;

    var resp = await client.PostAsync($"/api/applications/{id}/submit", null);

    resp.EnsureSuccessStatusCode();
    var app = await client.GetFromJsonAsync<ApplicationDto>($"/api/applications/{id}");
    Assert.Equal("Submitted", app!.Status);          // success criterion from FEAT record
    Assert.True(_emailSpy.Sent.Any(e => e.ApplicationId == id));
}
```

## Feature (UI flow) — Playwright (React)

```ts
// Parity_FEAT_001_TafWizardSixSteps
test('travel application wizard completes all six legacy steps', async ({ page }) => {
  await page.goto('/applications/new');
  for (const step of ['Employee', 'Travel', 'Funding', 'Documents', 'Approvals', 'Submitted']) {
    await expect(page.getByRole('tab', { name: step })).toBeVisible();
  }
  // fill required fields per the FEAT success criteria, then submit
  await page.getByRole('button', { name: 'Submit' }).click();
  await expect(page.getByText('Submitted')).toBeVisible();
});
```

## Data object — shape equivalence (xUnit)

```csharp
// Parity_DO_007_TravelApplicationViewModel
[Fact]
public void Dto_HasAllLegacyFields_WithMatchingTypes()
{
    var expected = LegacyShape.Load("DO-007");       // fields+types from registry yaml
    var actual = JsonShape.Of<TravelApplicationDto>();
    Assert.Equal(expected, actual);                   // names, types, nullability
}
```

## Entity — EF Core model parity (xUnit)

```csharp
// Parity_ENT_001_TravelApplication
[Fact]
public void Entity_PreservesColumnsKeysAndRelationships()
{
    var et = _ctx.Model.FindEntityType(typeof(TravelApplication))!;
    Assert.Equal("ApplicationID", et.FindPrimaryKey()!.Properties.Single().Name);
    Assert.Contains(et.GetNavigations(), n => n.Name == nameof(TravelApplication.CostDetails));
    // assert each field from the ENT record exists with the right column type
}
```

## Integration — contract/smoke (xUnit / azure-validate)

```csharp
// Parity_INT_002_EmailNotification
[Fact]
public async Task Email_SendsThroughModernBinding()
{
    var sent = await _emailSender.SendAsync(TestData.ApprovalEmail());
    Assert.True(sent.Successful);                     // ACS Email replaces legacy SMTP
}
```

For auth (`INT` Entra ID) and infra bindings, prefer a smoke test in the
deployed/staging environment and let `azure-validate` confirm role assignments
and managed-identity access.
