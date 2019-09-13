**Debian Buster upgrade**

On receive error 
> ================ EXCEPTION ================
>
> System.AggregateException
>
> One or more errors occurred. (The SSL connection could not be established, see inner exception.)

The most appropriate way to fix this issue, set CLR_OPENSSL_VERSION_OVERRIDE=1.1 environment.

**export CLR_OPENSSL_VERSION_OVERRIDE=1.1**
