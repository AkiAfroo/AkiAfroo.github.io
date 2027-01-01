---
title: "My e-ink tablet talked too much. Now it just reads and writes."
date: 2026-10-15 12:00:00 +0200
categories: [Privacy, Hardware]
tags: [android, e-ink, telemetry, boox, root, reverse-engineering, iot]
description: "My BOOX e-ink tablet was quietly phoning home while I read. So I logged it, then rebuilt the thing to stop it. Telemetry, a soft brick, an EDL cable, and appliances that talk too much."
---

I own a BOOX Go 10.3, an Android e-ink tablet with a Snapdragon 680 and 4 GB of RAM. I really like the hardware. But I got curious about what it was doing online while I was reading, so I started logging its connections and looking inside the apps that came with it.

This is some of what I found on mine:

- The launcher was calling a BOOX server to report whether the tablet was locked, and to ask if there were any remote requests waiting, like locking it or changing the password. It looks like an anti-theft feature, and I saw nothing to suggest it could run arbitrary code. Still, I don't use it and it was checking in anyway.
- The clock and Android's internet check had been moved from the standard Android servers to BOOX's. The tablet was also asking other time servers, no matter what Android was set to. That's harmless, but every request shows them your IP address.
- The handwriting recognition was queuing usage statistics for Google, with an installation ID attached.
- I blocked one BOOX domain and a system process kept connecting to it by IP.
- Several apps came with third-party code for cloud storage, analytics, voice and logins that I never use.

I'm not saying there's bad intent behind it. A lot of this is there to make normal features work. I just don't use those features, and I'd like to be the one who decides what leaves my tablet.

## First I had to bring it back to life

You need root for almost everything below, and trying to root it is how I broke it. I was testing versions of Magisk, the usual tool for this, and flashed a boot image that had been put together badly. From then on the tablet showed the BOOX logo for about 30 seconds and crashed. Every time.

It was a soft brick: only the boot partition was wrong. But I had no easy way to fix it. The tablet has a single button, flashing over fastboot is disabled, and the official update was rejected for being older than the version I already had.

What saved it was an EDL cable. It's a USB cable with a small button that puts Qualcomm chips into an emergency mode, where you can write to the storage even if Android won't start. I tried making one first by cutting up a USB cable. Around six attempts, nothing. The one I bought worked first time.

I put the original boot image back, saw the desktop again, and that same day flashed a good image with Magisk. The tablet had been dead for more than six weeks.

If you're thinking of doing something similar, buy the cable before you need it. Keep a copy of your original boot image too, and find the EDL loader for your chip. Without those, the cable won't help you much.

## What I blocked

I started with 100 domains used for telemetry, cloud and other third-party services. The full list is at the end.

Then came 52 IP addresses. 16 of them are BOOX servers, and the other 36 were written directly into the apps, so blocking domain names does nothing against them.

The last block is much cruder: 5,499 IPv4 ranges and 2,020 IPv6 ranges that cover a whole region. That's about 8% of all the IPv4 addresses that exist. Most of them have nothing to do with telemetry, but my tablet has no reason to talk to them either.

I also rebuilt the launcher and took out more than 9,000 classes of cloud, telemetry and other third-party code. I call the whole thing Noox.

## Rewriting ksync

This was the biggest job. ksync is an app that runs in the background, and despite the name it does a lot more than sync files. It handles accounts, cloud notes, messages from BOOX, handwriting recognition, voice, translation and the AI assistant. It ran with system privileges, and according to its code, its requests to BOOX included the tablet's MAC address and a unique device ID.

Deleting it wasn't an option, because the launcher, the notes app and the reader all expect to find it. So I logged which of its functions they really called, and there were only a few. With that I wrote my own version, about 1,300 lines of code.

Mine has no BOOX account, no cloud and no messages. If another app asks, it says there's nothing to sync. Handwriting is converted to text on the tablet itself, and it only goes online if I ask it to download a language model. The AI assistant still works, but with my own API key and a provider I picked. It also runs as a normal app now, without system privileges.

The app went from 83 MB to 10 MB, and from about 95 MB of RAM to about 22 MB. I did lose voice-to-text and translation along the way, but I don't use them.

## What I lost and what I got

I lost the BOOX account, its cloud sync, its store and a few online features.

In return I have a tablet for reading and writing, which is why I bought it. It also has more free memory. I used to see around 1.1 GB free, sometimes less. After turning off Google services and other things I don't use, it showed 2.3 GB when I took the screenshot above.

If you want to try this with a device of your own, don't stop at a list of blocked domains. Look at the traffic as well, because some of it never goes through DNS.

## When did a fridge stop being just a fridge?

A tablet at least needs the internet for some things. What I find harder to understand is everything else at home. Microwaves, washing machines, dryers, fridges, TVs. More and more of them want your Wi-Fi and an account.

A fridge used to keep food cold and that was it. Now you can buy one with cameras inside that recognises your food, warns you when it's about to expire, suggests recipes and writes your shopping list. It's all sold as making your life easier. Put it together and it's a profile of your home: what you eat, what you buy and when you're in the kitchen.

It goes down to the door. With Home Connect, the platform Bosch and Siemens use, you can log every time the fridge is opened in an online spreadsheet. If you can get that list on the internet, the data has already left your kitchen. And in 2025 Samsung started testing ads on the screens of some of its fridges in the US, which cost $1,800 or more.

TVs are worse. In September this year, Gamers Nexus and Level1Techs published a long investigation into LG's. They reported that the TV could capture audio from the room with the screen off, save it when there was no internet and upload it once the connection came back. It was also reported that muting the microphone in the settings didn't help, because there was a second one that stayed on.

LG denies recording in standby, and some of the audio tests were reportedly done on a TV that had been hacked first. But LG does admit that its TVs scan your home network. And only a few months earlier it had settled with the state of Texas, without admitting fault, and agreed to stop collecting what people watch without their informed consent. You pay for the TV, you put it in your living room, and it takes a lawsuit to get asked first.

The rest of the house isn't much better. In 2023 the British consumer group Which? found that LG and Hoover wouldn't let you use their washing machine apps without giving your date of birth. A year later it tested three air fryers, and all three wanted permission to record audio on your phone. I'd love to know what an air fryer needs to listen to.

I haven't tested every appliance out there, so I can't tell you what each one sends. But this doesn't look like it's slowing down. IoT Analytics counted 21 billion connected devices in 2025, between homes and businesses, and expects almost 38 billion by 2030.

I could fix my tablet because I managed to get root on it. Most people can't do that with a washing machine. What you can do is not give it the Wi-Fi password if it washes just as well without it.

Has anyone here done something similar with a tablet or an e-reader? I'd like to know what you found.

## The 100 blocked domains

Not all of these were receiving data. I found signs of use for 14 of them, in logs, system settings or code that was running, and I've marked those with an asterisk (`*`). Even then, it doesn't mean they all received personal data. The rest were just there, inside the software that came with the tablet, and I blocked them to be safe. Some are ordinary services that have nothing to do with telemetry.

**BOOX (26)**

```
boox.com
cb.boox.com *
data.boox.com
en-client.boox.com
en-data.boox.com *
en-log.boox.com *
en-lon.boox.com
en-ntp.boox.com *
eu-client.boox.com
eu-log.boox.com *
eu-ntp.boox.com
eur.boox.com
eurcb.boox.com
help.boox.com
index1.boox.com
index2.boox.com
index3.boox.com
index4.boox.com
index5.boox.com
log.boox.com
ntp1.boox.com *
ntp2.boox.com *
push.boox.com *
support.boox.com
test.boox.com
www.boox.com
```

**Send2Boox (12)**

```
cb.send2boox.com
client.send2boox.com
dev-client.send2boox.com
dev.send2boox.com
index1.send2boox.com
index2.send2boox.com
index3.send2boox.com
index4.send2boox.com
index5.send2boox.com
ntp.send2boox.com
send2boox.com
www.send2boox.com
```

**Onyx websites (7)**

```
h5.dev.sao.cn
h5.sao.cn
onyx-international.cn
onyx-international.com
sao.cn
www.onyx-international.cn
www.onyx-international.com
```

**Alibaba Cloud: storage and DNS services (9)**

```
adash.man.aliyuncs.com
httpdns-sc.aliyuncs.com
onyx-static.oss-cn-shenzhen.aliyuncs.com
oss-cn-beijing.aliyuncs.com
oss-cn-hangzhou.aliyuncs.com
oss-cn-shenzhen.aliyuncs.com
oss-eu-central-1.aliyuncs.com *
oss-us-west-1.aliyuncs.com
oss.aliyuncs.com
```

**Tencent: analytics, crash reporting and WeChat (10)**

```
android.bugly.qq.com
api.ai.qq.com
api.weixin.qq.com
bugly.qq.com
debugtbs.qq.com
long.open.weixin.qq.com
mta.qq.com
open.t.qq.com
open.weixin.qq.com
pingma.qq.com
```

**Baidu: translation, voice, search and cloud (15)**

```
api.fanyi.baidu.com
audiotest.baidu.com
d.pcs.baidu.com
httpsdns.baidu.com
openapi.baidu.com
pan.baidu.com
suggestion.baidu.com
tsn.baidu.com
tts.baidu.com
upl.baidu.com
vop.baidu.com
vse.baidu.com
wapbaike.baidu.com
www.baidu.com
yuyin.baidu.com
```

**ByteDance: speech-to-text (3)**

```
openspeech.bytedance.com *
openspeech.byteoversea.com *
ic.snssdk.com *
```

**iFlytek: voice (5)**

```
dev.voicecloud.cn
iss.openspeech.cn
openapi.openspeech.cn
wke.openspeech.cn
www.xunfei.cn
```

**Google: analytics and crash reporting (5)**

```
firebaselogging.googleapis.com *
firebaselogging-pa.googleapis.com
app-measurement.com
crashlyticsreports-pa.googleapis.com
firebase-settings.crashlytics.com
```

**Public time servers (5)**

```
cn.pool.ntp.org *
0.cn.pool.ntp.org
1.cn.pool.ntp.org
2.cn.pool.ntp.org
3.cn.pool.ntp.org
```

**Others: Weibo, China Telecom and Dedao (3)**

```
api.t.sina.com.cn
ebook.dedao.cn
open.e.189.cn
```
