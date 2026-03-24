# EF Core Conventions

<!-- activation: glob **/*.cs -->

When working on any C# file, apply these EF Core rules.

## Entity Configuration

Use **Fluent API only** — no data annotations on entities:

```csharp
// Infrastructure/Persistence/Configurations/BookingConfiguration.cs
public sealed class BookingConfiguration : IEntityTypeConfiguration<Booking>
{
    public void Configure(EntityTypeBuilder<Booking> builder)
    {
        builder.HasKey(b => b.Id);
        builder.Property(b => b.Status)
               .HasConversion<string>()
               .IsRequired();
        builder.Property(b => b.PricePerHalfHour)
               .HasPrecision(18, 2);
        builder.HasOne(b => b.Field)
               .WithMany(f => f.Bookings)
               .HasForeignKey(b => b.FieldId)
               .OnDelete(DeleteBehavior.Restrict);
    }
}
```

Register all configurations with:
```csharp
modelBuilder.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly);
```

## Query Rules

- Always use `.AsNoTracking()` on read-only queries.
- Use `.Select()` projections for list queries — never load full entities for read-only DTOs.
- Pass `CancellationToken` to every async EF Core call.
- Use `.AsSplitQuery()` when loading multiple collections to avoid Cartesian explosion.

## Soft Delete

Use a `IsDeleted` flag with a global query filter:
```csharp
modelBuilder.Entity<Booking>().HasQueryFilter(b => !b.IsDeleted);
```

## Concurrency

For booking overlap checks, use `READ COMMITTED` transactions and a filtered unique index —
not optimistic concurrency tokens. Example:
```csharp
builder.HasIndex(b => new { b.FieldId, b.StartTime, b.EndTime })
       .HasFilter("[Status] != 'Cancelled'")
       .IsUnique();
```
