# Changes in Program.cs

## Use Http.Sys to provide Authentication instead of Kestrel

Http.Sys can support both NTLM and Negotiate(Kerberos based), Kestrel only supports Negotiate.

    builder.WebHost.UseHttpSys(options => {
        options.Authentication.Schemes = AuthenticationSchemes.Negotiate | AuthenticationSchemes.NTLM;
        options.Authentication.AllowAnonymous = false;
    });

## Add Authentication scheme and Authorization policy to Authorize
Can replace any requirements needed or not use any policies (This in fact is called custom Authorization handler).

    // Add Windows Authentication and Authorization and customize the Authorization policy
    // with custom requirement
    // builder.Services.AddAuthentication(NegotiateDefaults.AuthenticationScheme).AddNegotiate();

    builder.Services.AddAuthentication(HttpSysDefaults.AuthenticationScheme);
    builder.Services.AddAuthorization(options =>
        // By default, all incoming requests will be authorized according to the default policy.

        // This will not use any antuhorization requirements, and not use GridCommon2 to authorize
        //options.FallbackPolicy = new AuthorizationPolicyBuilder().RequireAuthenticatedUser().Build());

        // This will use the specific authorization requirements to process the authorize, 
        // can be replaced with any requirements actually needed,
        // GridCommon2 is still not the unique choice
        options.FallbackPolicy = new AuthorizationPolicyBuilder()
            .RequireAuthenticatedUser()
            .AddRequirements(new CustomAuthorizeRequirement())
            .Build()
    );

## Add HttpContextAccessor for middlewares 
Needs to add HttpContextAccessor for the override context that has no HttpContext to get any register services, like Authorization handler

    // Add the HttpContextAccessor for the middlewares and handlers that
    // have no HttpContext to get the JsonOptions from the AddJsonOptions
    builder.Services.AddHttpContextAccessor();

## Some settings will lead to CORS issues
HttpsRedirection middleware will lead to CORS issues when in development using axios calls, it will redirect the preflight request and make preflight fails.

    // Use Https redirection will maybe lead to preflight failed and get CORS issues
    app.UseHttpsRedirection();


# Changes to PrincipalIdentity
We change the principal identity to claims identity, actually, the modern systems will use claims instead of principals for the identity, claims have wider compatible with many systems, like AD, AAD and etc. Also claims have many ClaimTypes to set the user's identity. Kerberos will always get claims from AD or AAD.

    var claims = new List<Claim>() {
        new Claim(ClaimTypes.UserData, userDataClaimString),
        new Claim(ClaimTypes.NameIdentifier, userProfile.LoginIDDTO.Code),
        new Claim(ClaimTypes.Name, userProfile.Name)
    };
    userIdentity = new UserIdentity(claims);

We also set up the UserClaims.cs and UserIdentity.cs for further usage and convenience. Both of them will host the user profile response from GridCommon2 or other user profile systems.

# Changes to AuthControllerBase
Because the changes above, we also change the AuthControllerBase to make ApiControllers to get the correct user profile data.

        /// <summary>
        /// To indicate the authenticated contractor user principal
        /// </summary>
        protected UserClaims? AuthenticatedUserClaims {
            get {
                var customClaims = (ControllerContext.HttpContext.User.Identities
                    .SingleOrDefault(i => i.GetType() == typeof(UserIdentity), new UserIdentity())
                    as UserIdentity)
                    ?.CustomClaims;
                return customClaims;
            }
        }

        /// <summary>
        /// To indicate the authenticated contractor user identity
        /// </summary>
        protected UserIdentity? AuthenticatedUserIdentity {
            get {
                var customIdentity = ControllerContext.HttpContext.User.Identities
                    .SingleOrDefault(i => i.GetType() == typeof(UserIdentity), new UserIdentity())
                    as UserIdentity;
                return customIdentity;
            }
        }

# Changes to Json serializer

We have migrated Json serializer from Newtonsoft.Json to System.Text.Json. DotNet 6 has great performance improvements in System.Text.Json, so we migrated to it. For the serialization will sometimes not recognise the inheritance for some nested types, we add a DTO converter to solve this. Check the JsonSettings folder and JsonGenericConverter.cs file.

And by default, the System.Text.Json will use Case-Insensitive mode and Camel-Case to serialize the result, we also configure new JsonOptions for this situation. Now default is Case-Sensitive and Pascal-Case and have the custom converters, and we can get the JsonOptions in any of our middlewares, controllers, handlers and filters by calling `HttpContext.RequestServices.GetService<IOptions<JsonOptions>>()`, so we add the `HttpContextAccessor` for this usage.


# Some problems we have found

We also have found some problems that may exist in the framework. First is:

    // Add AutoMapper
    builder.Services.AddAutoMapper(typeof(Service.MapperProfiles.UserProfile).Assembly);

`AddAuthoMapper` will not work properly since framework has changed from Microsoft.DI to Autofac, `AddAuthoMapper` is an extension for Microsoft.DI, maybe we need to use the Nuget package 'AutoMapper.Contrib.Autofac.Dependencylnjection' instead to adjust Autofac.

Second is the EFCore Migration, the now Migration solution will set two arguments when running Add-Migration, one for the `--context <namespace>` and the other for `--startup-project <path>`. This is hard to maintain. We have found another solution that will separate the Migration like before and just needs only one argument `-project <namespace>` in every Add-Migration command and no arguments for Update-Database command. Check the link below:

[Separate Migration Project](https://docs.microsoft.com/en-us/ef/core/managing-schemas/migrations/projects?tabs=vs)



