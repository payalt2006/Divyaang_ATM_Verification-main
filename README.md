# Divaang_ATM_Verification

A python interface for identification and authentication of divaang (blind) person with intergrated IoT devices.

## Steps to run this project 
1) Move to the directory of the project where you have downloaded
2) On the address bar just simply write cmd or open command prompt on that directory
3) On the command prompt write 'python app.py'
4) Then open the main.py on any of the editors like visual studio and run main.py.
5) Boom! the interface start to ask for different steps for identification and verification
6) Hope this project helps! xD 

## Different steps for identification of person:
1) Identification using RFID
2) Identification using face

## Different steps for authentication of person:
3) Authentication using Fingerprint
4) Authentication using mobile location (an app named locationtrack)
5) Authentication using speech recognition 


## After all these steps if the person is found to be legitimate then the interface asks person how much to withdraw and then analyzes the amount said by the customer and processes the amount and if the person is not found to be legitimate then the interface gives error.


## Project Working Video: 
https://drive.google.com/file/d/1geCalDn-BxHHniMBNVru4orXGQlkTRLP/view?usp=share_link

## Full Project Code : 
https://drive.google.com/file/d/1OM6Yk2axh-7SjCcP3Hm5m1hqbMnQjjDH/view?usp=share_link

## Project Structure

```
app.py                          -> Flask routes including /speech amount handling
faceRec.py / fingerRec.py       -> face and fingerprint verification helpers
locationRec.py                  -> mobile location verification
feature_extraction.py / preprocess.py -> voice feature pipeline (MFCC, VAD)
parameters.py                   -> model paths, sample rate and threshold config
recognize_final.py / test.py    -> voice recognition scripts
new_user_registration_final.py  -> enrollment flow for new users
templates/                      -> Flask HTML templates
Arduino/                        -> sketches for RFID, fingerprint and servo control
data/embed & data/wav           -> enrolled speaker embeddings and samples
```

## Additional Documentation

Detailed guides live in the [`docs/`](docs) folder - start with `docs/SETUP.md` for local development, `docs/ARCHITECTURE.md` for the codebase overview and `docs/TROUBLESHOOTING.md` if something does not work as expected.

## Documentation Index

| Document | Description |
| --- | --- |
| [docs/SETUP.md](docs/SETUP.md) | Local setup and installation |
| [docs/USAGE.md](docs/USAGE.md) | Usage walkthrough and examples |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Architecture and data flow |
| [docs/CONFIGURATION.md](docs/CONFIGURATION.md) | Configuration reference |
| [docs/TESTING.md](docs/TESTING.md) | Testing guide |
| [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) | Deployment guide |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | Common issues and fixes |
| [docs/FAQ.md](docs/FAQ.md) | Frequently asked questions |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Project roadmap |
| [CHANGELOG.md](CHANGELOG.md) | Changelog |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Contributing guidelines |
