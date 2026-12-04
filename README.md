# Litmus NVR for Unraid

Unraid Community Apps template for [Litmus NVR](https://litmusnvr.com), a free AI NVR for the IP cameras you already have.

## Install

In Unraid, open **Apps**, search for **Litmus NVR** and install. Then open `http://<unraid-ip>:8128/` and enter the setup code from the container log.

## Notes

- The template uses host networking so Litmus can find cameras on your network.
- Recordings go to the **Recordings and history** path. Point it at a share with enough space.
- Unraid already runs avahi-daemon, so the template sets `LITMUS_AVAHI=0`. Add Litmus in Home Assistant by its address.
- Container image and Docker details: [grablo/litmus-docker](https://github.com/grablo/litmus-docker).

## License

The template files in this repository are MIT licensed. Litmus NVR itself is proprietary software of Grablo Inc., free to use.
