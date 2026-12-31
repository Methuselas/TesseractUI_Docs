# Image generation

[Home](../README.md) · [Tools](../architecture/components/Tools.md) · [Inference guide](Inference.md)

An Agent can make an image with the `generate_image` Tool. The picture arrives in the chat as a file. You choose where it is drawn; the model cannot change that choice.

## Three ways to draw

| Route | What it needs | State |
| --- | --- | --- |
| **Built-in engine** | [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp), installed from the Servers page, and image model files | Built; being tested |
| **An API or your own image server** | An address, and for a paid service a key held in an environment variable | Working in development builds |
| **ComfyUI** | A ComfyUI you run, and one of your workflows | Built; being tested |

A paid service is never chosen for you.

## The built-in engine

No ComfyUI is needed. Choose the image model file, and the text encoder and VAE if the model needs them, from your downloads or from anywhere on your computer. The engine runs once per image and then closes. Before it draws, an idle chat model on TesseractUI's own server is unloaded to free graphics memory; it loads again when you next need it.

## ComfyUI

Choose a recent ComfyUI run, or paste a workflow in API form. TesseractUI shows its settings, with the choices ComfyUI reports, and you set them once. The model supplies only the prompt. Each image gets a new seed, and stopping a turn cancels only TesseractUI's own job.
