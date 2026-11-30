---
title: "CCDL2 Certification Review"
date: 2026-11-29T19:41:37+07:00
draft: false
toc: true
images:
tags:
  - rant
  - certified-cyberdefender-level-2
  - ccdl2
  - cyberdefenders
  - certification
---

## Preface

ผมเพิ่งผ่านการสอบ Certified Cyberdefender Level 2 (CCDL2) ของ [CyberDefenders](https://cyberdefenders.org/) เป็นประสบการณ์สอบ hands-on certification ฝั่ง blue team ใบล่าสุดต่อจาก [CDSA](/posts/htb-cdsa-certification-review) เมื่อกลางปีที่แล้ว

<center><div data-iframe-width="150" data-iframe-height="270" data-share-badge-id="95e8cdf0-88c7-4f05-b2db-31eae368c917" data-share-badge-host="https://www.credly.com"></div><script type="text/javascript" async src="//cdn.credly.com/assets/utilities/embed.js"></script></center>

## CCDL2 Course Overview

CCDL2 เป็น [Intermediate-Level SOC Analyst Certification](https://cyberdefenders.org/certifications/certified-cyberdefender-level2/) (ชื่อเดิมคือ CCD เพิ่งเปลี่ยนตอนเดือน มี.ค. 69) ตัวคอร์สหลักๆ จะแบ่งเป็น 2 ส่วน คือส่วนที่เป็นเนื้อหาที่ใช้สอบ และส่วนที่เป็นความรู้เพิ่มเติม (Optional)

เนื้อหาที่ใช้สอบจะแบ่งเป็น 4 หัวข้อใหญ่ๆ ได้แก่

* Network Forensics
* Disk Forensics
* Memory Forensics
* Threat Hunting

ส่วนที่เป็นความรู้เพิ่มเติมก็จะมี Security Operations Fundamentals, Incident Response, Email Security, Malware Analysis, และ Advanced Threat Scenarios

เมื่อลงทะเบียนแล้วจะมีเวลาเรียนทั้งหมดรวม 4 เดือน และมีโอกาสสอบได้ 2 ครั้ง โดยต้องสอบครั้งแรกภายใน 3 เดือน

ผมลงทะเบียนเรียนไว้ตั้งแต่ช่วงต้นเดือนกันยายน 2569 แต่แทบไม่ได้เข้าไปเรียนจนถึงต้นเดือน พ.ย. เลยต้องมานั่งไถคอร์สเรียนเพื่อให้พร้อมสอบครั้งแรกก่อนหมดอายุ 😫

เนื้อหาโดยรวมน่าจะเหมาะกับคนที่มีความรู้และทักษะด้าน DFIR (Digital Forensics and Incident Response) มาบ้างแล้ว โดยส่วนตัวผมรู้สึกว่าถ้าไม่เคยเรียน [BTL1](/posts/btl1-certification-review) และ CDSA มาก่อน น่าจะต้องใช้เวลาทำความเข้าใจกับเนื้อหาพอสมควร

## CCDL2 Exam Overview

เราสามารถเริ่มสอบเมื่อไรก็ได้ ไม่ต้องจองเวลา และ(ยัง)ไม่มี proctor เมื่อกดปุ่มเริ่มสอบแล้วจะมีนาฬิกานับถอยหลังให้ 48 ชั่วโมง เราต้องตอบคำถามจาก scenario ที่กำหนด เพื่อทำคะแนนให้ได้อย่างน้อย 70% และไม่ต้องทำ report ส่ง (เย้ๆๆๆ)

ข้อสอบจะแบ่งออกเป็น 4 section ตามเนื้อหาที่ใช้สอบข้างบน แต่ละ section จะมีคำถามให้ตอบหลายข้อ สิ่งที่ควรระวังคือ เวลาตอบจะไม่มี pattern หน้าตาของคำตอบที่ต้องใส่ และไม่มี feedback ให้ว่าตอบถูกหรือผิด ซึ่งต่างจากตอนทำ lab 😑

เราสามารถใส่เหตุผลใต้คำตอบแต่ละข้อได้ ว่าคิดยังไงถึงตอบแบบนี้ (เดาว่าอาจจะได้ partial score ถ้าไอเดียมาถูกทางแต่บังเอิญตอบผิด) 🤔

การตรวจข้อสอบและให้คะแนนทำโดยทีมงาน CyberDefenders (ไม่ได้ใช้ AI) โดยจะได้ผลสอบภายใน 14 วันทำการ

## My Exam Experience

ผมเริ่มสอบช่วงสายๆ ของวันที่ 27 พ.ย. 69 และกด Submit Exam ตอนเย็นวันที่ 28 พ.ย. 69 คาดว่าใช้เวลาไปประมาณ 20 ชั่วโมง ไม่รวมเวลาพัก

สำหรับประสบการณ์สอบ ผมมีความรู้สึกคล้ายๆ ตอนสอบ CDSA ประมาณหนึ่ง แต่จะมี hands-on digital forensics ให้เล่นเยอะกว่า ทั้ง network, disk, และ memory

ข้อสอบโดยรวมสนุกและน่าสนใจ การทำ investigation และ forensics จะทำผ่าน web browser ทั้งหมด ระบบสอบค่อนข้างเสถียรมากๆ เปิดทิ้งไว้ข้ามคืนก็ไม่เจอปัญหาอะไร 😊

## The Result

ผมกด Submit Exam ไปตอนเย็นวันเสาร์ เลยกะว่าคงต้องรอถึงวันจันทร์เป็นอย่างเร็วถึงจะมีคนตรวจให้ แต่ปรากฎว่าตอนเย็นวันอาทิตย์ได้เมลจาก CyberDefenders ว่าสอบผ่านแล้วนะ ให้ไปเคลม badge ใน Credly ได้เลย ถ้านับเวลาก็ประมาณ 24 ชั่วโมงพอดี 🎉

สำหรับ certificate ของ CCDL2 จะหน้าตาประมาณนี้

{{<image src="/img/ccdl2-certification-review/ccdl2-certificate.png" alt="CCDL2 Certificate" position="center" style="box-shadow: 0 5px 10px 0 rgba(0,0,0,0.2); margin-bottom: 1.5em;">}}

## CCDL2 Exam Tips

แนะนำว่าให้เรียนคอร์สสำหรับ SOC analyst ระดับ beginner มาก่อน จะได้ไม่เหวอครับ (น่าจะเป็นที่มาว่าทำไมเค้าถึงเปิดตัวคอร์ส CCDL1 แล้วเปลี่ยน CCD เดิมเป็น CCDL2)

และก่อนสอบควรทำ Capstone Labs ในเนื้อหาบทเรียนให้ครบ จะช่วยให้คุ้นเคยกับรูปแบบคำถามและแนวทางในการหาคำตอบตอนสอบจริง 😁
