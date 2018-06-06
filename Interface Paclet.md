<a id="interface-paclet" style="width:0;height:0;margin:0;padding:0;">&zwnj;</a>

# Interface Paclet

*Note that the interface paclet is in beta. Please report features that don't work on its * *[GitHub Issues page](https://github.com/b3m2a1/mathematica-PublicPacletServer/issues)* *.*

There is an interface paclet for the server. You can get it off the server and then to load it run:

```mathematica
<<PublicPacletServer`
```

It supports a number of different methods

<a id="registering-a-paclet" style="width:0;height:0;margin:0;padding:0;">&zwnj;</a>

## Registering a Paclet

To register a paclet you simply call the  ```"RegisterPaclet"```  method of the server: 

```mathematica
PublicPacletServer[
  "RegisterPaclet", 
  <|
    "Name"->"YourPacletName",
    "URL"->"https://github.com/your/yourCoolPaclet",
    "Author"->"Your Name"
    |>
  ]
```

<a id="requesting-a-paclet-update" style="width:0;height:0;margin:0;padding:0;">&zwnj;</a>

## Requesting a Paclet Update

To request an update to a paclet you submitted you can call the  ```"RequestPacletUpdate"```  method of the server: 

```mathematica
PublicPacletServer["RequestPacletUpdate", "YourPacletName"]
```

<a id="creating-a-fork" style="width:0;height:0;margin:0;padding:0;">&zwnj;</a>

## Creating a Fork

You can create a fork of the server in your own personal GitHub space by running

```mathematica
PublicPacletServer["Fork"]
```

<a id="creating-a-clone" style="width:0;height:0;margin:0;padding:0;">&zwnj;</a>

## Creating a Clone

If you have a fork of the server, you can clone that via

```mathematica
PublicPacletServer["Clone"]
```

<a id="submitting-a-paclet" style="width:0;height:0;margin:0;padding:0;">&zwnj;</a>

## Submitting a Paclet

To submit a paclet that can be found via  ```PacletFind```  you can just run

```mathematica
PublicPacletServer["SubmitPacletToFork", "YourPacletName"]
```

If it can't be found you'll need to pass the path to its file or the directory that it's built from

<a id="submitting-a-pull-request" style="width:0;height:0;margin:0;padding:0;">&zwnj;</a>

## Submitting a Pull Request

After making changes you can submit a pull request by:

```mathematica
PublicPacletServer["SubmitPullRequest"]
```