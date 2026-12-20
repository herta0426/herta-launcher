# Herta

Herta is a private, personal-use Windows build of [PCL Community Edition](https://github.com/PCL-Community/PCL-CE) (PCL CE), a launcher for Minecraft: Java Edition.

## About

- Herta is self-compiled from PCL CE for its author's own use on their own computer.
- It is used to install, manage, and launch Minecraft: Java Edition instances.
- It is not publicly distributed. This repository is the project's public information page for the Microsoft AppID review and contains documentation only; it does not contain the launcher's source code or binaries.
- The build uses its own Microsoft Entra application client ID for Microsoft account sign-in.

## Build notes

This personal build restores the local launcher's Minecraft download and installation entry points that were temporarily disabled by the upstream regional policy. Microsoft sign-in and account handling use the upstream PCL CE implementation.

## Microsoft sign-in

Herta signs in with a personal Microsoft account using Microsoft OAuth and the standard Xbox Live, XSTS, and Minecraft Services flow. It is used only by its author for the author's own Microsoft account and Minecraft: Java Edition installation.

## Notice

Herta is an independent personal project and is not affiliated with, sponsored by, or endorsed by Mojang Studios, Microsoft, or the PCL Community team. Minecraft is a trademark of Mojang Synergies AB.
