# ApolloGate

# Table of Contents

- [Overview](#ApolloGate-Overview)
- [Reference](#ApolloGate-Reference)

# Overview

ApolloGate is a python-based C2 redirector built to run as an Azure Function Application, inspired by <https://github.com/Flangvik/AzureC2Relay>, which provides the capability of redirecting the apollo agent's HTTPX C2 profile callback to the Mythic server. This redirector allows us to hide the true location of our Mythic server (see [TE063 C2 Channels](/display/STA/TE063+C2+Channels) article), while also using Microsoft services to bypass web content categorisation.

# Reference

- [First Time Setup: Attacking Platform](/display/STA/First+Time+Setup%3A+Attacking+Platform)
- [TE063 C2 Channels](/display/STA/TE063+C2+Channels)
- <https://bitbucket.cybercx.com.au/projects/PTPRIV/repos/apollogate/browse>