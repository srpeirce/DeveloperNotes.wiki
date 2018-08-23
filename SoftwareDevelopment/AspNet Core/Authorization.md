# Authorization

We should use claims based auth for any new projects. 

- Principal - this is someone or something (e.g. an API)
- Claims - These are claims about a person in key value pair. They don't require a value.
- Policy - This is made up of requirements. Policies can be applied to filter pipeline, controller, or actions. Requirements must be satisfied to allow access to resource. E.g. "CanOpenPremiumBankAccount" has 2 requirements, "CustomerIsOver18" and "CustomerEarnsMoreThan50k".
- Requirement - this is something that must be satisfied. E.g "CustomerIsOver18".
  - Can make these slightly more generic, e.g. `CustomerIsOver(int age)`
- Handler - A requirement can have multiple handlers, these actually do the checks that the requirements are met.

```
public void ConfigureServices(IServiceCollection services)
{
    services.AddAuthorization(options => {
        options.AddPolicy("CanOpenPremiumBankAccount", policyBuilder =>
            policyBuilder.AddRequirements(new MinimumAgeRequirement(18))
            policyBuilder.AddRequirements(new MinimumEarningsRequirement(50,000)));
    });

    services.AddSingleton<IAuthorizationHandler, MinimumAgeHandler>();
    services.AddSingleton<IAuthorizationHandler, MinimumEarnings>();
}

// if you have scoped dependencies, then you must register the handler as scoped; otherwise, singleton is fine. 
```

```
public class MinimumAgeHandler :
        AuthorizationHandler<MinimumAgeRequirement>
    {

```

Where possible use declarative style, e.g. [Authorize("CanOpenPremiumBankAccount")].
Unfortunately this isn't always possible if need some other data, e.g. from database. This will result in imperative style.

You should use the IAuthorixationService instead of checking inline.
```

private IAuthorizationService _authService     
                1
    public BankAccountController(IAuthorizationService authService)     1
    {                                                              1
        _authService = authService;                                1
    }   

[Authorize]                                                    
    public async Task<IActionResult> Transfer(int id)
    {
        var bankAccount = _service.GetBankAccount(id);                       
        var authResult = await _authService                        
            .AuthorizeAsync(User, bankAccount, "CanTransferMoneyFromAccount");      

        if (!authResult.Succeeded)                                 
        {                                                          
            return new ForbidResult();                             
        }                                                          

        //transfer money

        return Success();                                  
    }
```