Network cameras connect straight to the hub: no agent is needed. The hub opens the camera's video stream and shows it live, to everyone who may see it. A camera can hang above a machine (it then shows on that machine's **Camera** tab) or watch a room.

USB webcams go through the agent. On the agent's page, open the **Cameras** tab, switch it on and enter its code on the hub's Add machine page, as for any device of the agent. Each webcam it finds then appears here, under **Space → Cameras**: name it and link it to a machine or a room, like a network camera. A USB webcam sends a still every 30 seconds (the Prusa Connect SDK's camera protocol, as PrusaLink does); the hub keeps the newest one. Its live view is still to come ([#96](https://github.com/CuriousTimo/Maker-Connect/issues/96)).

## Adding a camera

1. Open **Space → Cameras**.
2. Fill in the form:

   | Field | What to fill in |
   |---|---|
   | **Name** | Any name, e.g. `Above the MK4` |
   | **Address** | The camera's address: an `rtsp://` address, or an `onvif://` address (see below) |
   | **User** | The camera's user name, if it has one |
   | **Password** | The camera's password, if it has one. It is never shown again; when you change the camera later, leave it empty to keep it |
   | **On machine** | The machine it watches, or *None: a room camera* |
   | **Room camera seen from** | For a room camera: from which role on people may see it (guest, member, admin, owner) |

3. Save. The camera shows live after a few seconds.

Put the user and the password in their own fields, not in the address. The hub adds them where the camera needs them.

## Which address?

### An ONVIF camera (easiest)

Most network cameras speak ONVIF. Then you only need the camera's IP address and its ONVIF port; the hub asks the camera itself for its video address.

```
onvif://192.168.60.72:8000
```

- `192.168.60.72` is the camera's IP address (look it up in your router or the camera's app).
- `8000` is the camera's **ONVIF port**. It differs per camera: 80, 8000, 8080 and 2020 are common. Without a port, the hub tries port 80. The LSC Smart Connect camera (with its ONVIF firmware) uses `8000`.
- The **User** and **Password** fields hold the camera's ONVIF login.

A camera often has more than one stream: a sharp main stream and a lighter sub stream. Without anything extra, the hub takes the first one (the camera's first *profile*). To take another, add `?subtype=` with its number, counting from 0:

```
onvif://192.168.60.72:8000?subtype=1
```

`subtype=1` is the camera's second profile, usually the sub stream: less sharp, but lighter on the network and the hub. A number the camera does not have gives the error `onvif: wrong subtype`.

### A plain RTSP address

If the camera does not speak ONVIF, or you know its stream address already, use that:

```
rtsp://192.168.1.20:554/stream
```

The part after the port differs per make; the camera's manual or its app tells it. Here too: user and password in their own fields.

## When it does not show

- **Nothing, or an error about the address:** check the IP address and the port. For ONVIF, try the other common ports (80, 8000, 8080, 2020).
- **A login error:** check the user and password in the camera's app. Some cameras have a separate ONVIF login.
- **`a camera password requires a username`:** a password was filled in without a user.
- **`no suitable video stream found`:** the camera sends video the hub cannot show. The hub shows H.264, H.265 and MJPEG; set the camera to H.264 in its app.
- The hub keeps trying by itself when a camera drops out, e.g. after a power cut; the viewers stay on the page.

Error messages never show the camera's password.
