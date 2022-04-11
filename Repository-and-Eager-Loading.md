# Repository and Eager Loading
## Disable Lazy Loading to improve performance
```
protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder) {
    optionsBuilder.UseLazyLoadingProxies(false);
}
```
* use Generic repository to manipulate individual Entity without loading relationships
```
RepositoryBase<T>(_dbContext);
```
## use custom repositories with Eager loading to load relationships
```
    return _dbSet.Where(expression)
        .Include(User => User.Department)
        .ToListAsync();
        
    return _dbSet
        .Include(User => User.PaySlips)
        .FirstOrDefaultAsync(expression);

```