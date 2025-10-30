FROM mcr.microsoft.com/devcontainers/base:ubuntu-22.04

SHELL ["/bin/bash", "-c"]

RUN sudo apt update && sudo apt -y install python3-pip python3-venv nodejs npm libsdl1.2debian libfdt1 libsdl2-dev
RUN pip install uv

USER vscode

RUN uv tool install pebble-tool
RUN ~/.local/bin/pebble sdk install latest