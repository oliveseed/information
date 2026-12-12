---
title: The Photorealism Trap
date: "2026-12-12"
description: "Be careful what you prompt for"
---

It’s been known that in order to AI-generate a natural-looking photorealistic image, the user might want to [avoid](https://www.reddit.com/r/StableDiffusion/comments/15dqapt) including the word “photorealistic” in the prompt.

Instead, the recommendation is to use words like “photo of…” or describe photographic attributes like focal length, shutter speed, or film stock. This activates the model’s learned concept of what photos look like, summoning those visual characteristics rather than those of whatever imagery typically gets labeled as “photorealistic.”

Strictly, the user’s desired output is not a photo. The output would be synthetic and AI-generated, so it would be photorealistic. But since the model _already_ generates synthetic content, you don’t want the model to think it’s generating something that’s supposed to be synthetic/photorealistic. To maximize photorealism, the model should be prompted to think that it’s generating a photo.

This is a situation where naming the desired outcome can make AI worse at achieving it. Neither the user nor the model is wrong. The user demands explicitly for the photorealism they want the output to have, and the model generates what it believes to be photorealistic. Yet, this can take the result further from what the user actually wants.

**Notes**
1. _Photorealistic_ is heavily associated with artwork, computer graphics, AI-generated images, and other synthetic content. The prevalence of non-photo content with "photorealistic" in the caption has shaped the word's practical meaning into “not quite a photo but close.” Real photos, on the other hand, are just photos anyway so it would be redundant to call them photorealistic.
