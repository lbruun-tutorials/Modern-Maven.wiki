


In a CI workflow you should always favor supplying credentials as environment variables instead of writing them 
to disk. Unfortunately, sometimes a `settings.xml` file is still required, but if so, it should look like this: