# Airomem-direct

This is simple plugin that makes all the persistence absolutely transparent. 
Just write a system as it was in the RAM - manipulate objects - and the storeg will be done behind the scene.

# Sample
`@Persistent
public class BankResource {

    @PersistentObject
    private Bank bank;
    
    @PUT
    @Path("/account")
    @Produces(MediaType.APPLICATION_JSON)
    public AccountDto putAccount() {
        return Politician.beatAroundTheBush(()
                -> accountAdapter.marshal(this.bank.registerNewAccount(BigDecimal.ZERO)));

    }
`

