# 목적 / 목표

집에 거울이 필요한데, 이왕이면 스마트한 기능이 있는 거울로 하고 싶다. 거울이 필요 없는데 굳이 만들 필요는 없음 :)

# 자료 조사

각자 개인의 환경/인테리어에 맞게 거울 크기와 용도(추가할 기능들..)를 정하고 자료 조사.

## Display / Monitor

* 24" 4:3 모니터: 대략 22"x13" (558x330mm)
* 22" 4:3 모니터: 대략 470x300mm
* 태블릿
* [랩탑 디스플레이를 라즈베리에서 사용하기](https://www.ebay.com/itm/M-NT68676-2A-LCD-Driver-HDMI-Kit-Turn-Laptop-Screen-into-Raspberry-Pi-Monitor-/121124750917)
* [Raspberry Pi rotate display 90 degree](https://linux.tips/tutorials/raspberry-pi-how-to-rotate-monitor-screen-90-or-270-degrees)
  * Append `display_rotate=1` to `/boot/config.txt` (0=no-rotation, 1=90, 2=180, 3=270, 0x10000=h-flip, 0x20000=v-flip)
  * Append `gpu_mem=128` to `/boot/config.txt`
  * __OpenGL Driver를 사용하는 경우, vc4-kms-v3d driver가 dispay의 rotate를 지원하지 않는다고 한다. 아래와 같이 수정해준다.__
```bash
tee -a ~/.config/lxsession/LXDE-pi/autostart << __EOF__
@xrandr --output HDMI-1 --rotate right
__EOF__
```

## Settings

### How to I use Emoji font?
```bash
# 1. Download the latest version
wget https://github.com/eosrei/emojione-color-font/releases/download/v1.4/EmojiOneColor-SVGinOT-Linux-1.4.tar.gz
# 2. Uncompress the file
tar zxf EmojiOneColor-SVGinOT-Linux-1.4.tar.gz
# 3. install Bitstream Vera font family
sudo apt-get install ttf-bitstream-vera
# 4. Run the installer
cd EmojiOneColor-SVGinOT-Linux-1.4 && ./install.sh
# 5. Clear
rm -rf EmojiOneColor-SVGinOT-Linux-1.4*
```

## Mirror (Film / Acrylic / Glass)

### Film

* [하프미러25](http://www.any-mall.co.kr/shop/shopdetail.html?branduid=111053&NaPm=ct%3Dijxz0abr%7Cci%3Dcheckout%7Ctr%3Dco%7Ctrx%3D%7Chk%3Da693fe3a0d4047c74cdf96b79d9b507b6e6cee22): 1524mm x 1M, 투과율 18%, 반사율 53%, 18,000원

### Acrylic

* [Amazon](https://www.amazon.com/12-Acrylic-See-Through-Mirror/dp/B01CZ35YJ6/ref=sr_1_4?s=home-garden&ie=UTF8&qid=1528961798&sr=1-4&keywords=two%2Bway%2Bmirror%2Bacrylic&th=1)
  * 12"x12" (305x305mm) $22.99
  * 12"x24" (305x610mm) $36.99
  * 18"x24" (457x610mm) $49.99
  * 24"x24" (610x610mm) $69.99
  * 24"x36" (610x914mm) $89.99

* [최가](http://www.choika.com/product/prodList.asp?pctg=01&ctg2=20150&ctg3=30595): 아크릴인 것 같음.
  * 900x1800mm 10만원(1mm, 2mm), 11만7천원(3mm)
  * 반사율/투과율 문의 결과: "50% 정도라 생각하시면 됩니다!" 라고 답변 받음.

### Glass

* [에이티옵트로닉스](http://www.atodisplay.com): 국내 업체
  * 800x1000mm(비강화)
    * 6T 제품: 140,000원/EA
    * 4T 제품: 162,000원/EA
    * 부가세 및 운임별도가
  * **450x1000mm 16만원**: 4T 멀티레이어 (반강화 처리 포함 / 반사 85%, 투과 35%, 5H, 지문방지코팅 포함) 
  * [스토어](http://atostore.com/product/list.html?cate_no=27): 비전도성 글라스, 반사율/투과율 선택 가능(50:50, 65:35, 75:25)
    * A3 (11.7"x16.5" / 297x420mm) 9만원
    * A4 (8.3"x11.7" / 210x297mm) 5만원
    * 850x1600mm 40만원

* [Two Way Mirrors](https://www.twowaymirrors.com/smart-mirror/)
  * 14"x18" (356x457mm) $69.95
  * 16"x20" (406x508mm) $99.95
  * 18"x24" (457x610mm) $139.95
  * 20"x24" (508x610mm) $169.95
  * 20"x30" (508x762mm) $199.95

* [Amazon](https://www.amazon.com/Two-Way-Glass-Mirror-Surveillance/dp/B07173L96J/ref=pd_sbs_201_4?_encoding=UTF8&pd_rd_i=B0732S9XB9&pd_rd_r=4MTXGR6NTP804DEMQZZB&pd_rd_w=01coT&pd_rd_wg=3bhTn&refRID=4MTXGR6NTP804DEMQZZB&th=1)
  * 12"x12" (305x305mm) $69.99
  * 12"x24" (305x610mm) $89.99
  * 18"x24" (457x610mm) $129.99

* [미라클글라스](http://www.xn--bj0bw3pba307bd2jdsv.com/sub.hub?id=sub3_10)
  * 1500x360mm 수량 3개로 견적 요청: 약 60만원으로 답변 받음

## Frame

### 직접 제작

* [문고리닷컴](http://www.moongori.com/goods/small_section?code=000900020001) - 재단 서비스
  * 스프러스 집성목 30x450mm 두께 12mm로 재단 견적시 약 3천원 정도 나옴.
  * [각재](http://www.moongori.com/goods/view?no=809305)
* [디바이스마트] (http://www.devicemart.co.kr/goods/alprofile.php#tab2)
  * 알루미늄 프로파일 : 30 x 30, 경량 0.85 Kg/m, 중량 1.07 Kg/m
  * 목재 절단/가공 서비스
* 알루미늄 프로파일 & 목재 프레임 
  * https://github.com/heuisam/magic_mirror_frame
  * 알루미늄 프로파일 프레임
     ![ALUMINUM](https://github.com/heuisam/magic_mirror_frame/blob/master/image/aluminum_frame.png?raw=true)
  * 목재 프레임
     ![Wood frame](https://github.com/heuisam/magic_mirror_frame/blob/master/image/wood_frame.png?raw=true)

### IKEA

* [RIBBA](https://www.ikea.com/kr/ko/catalog/products/50301618/#/40378458) - 재질: 섬유판, 포일
  * 21x30x4cm, 30x40x4cm, 40x50x4cm, 50x23x4cm, 50x70x4cm, 61x91x4cm
  * [국내 배송대행 61cmx91cm](http://pickkea.com/goods/goods_view.php?goodsNo=1000005761) - 배송비 포함 3만원 이하

## DIY References

* [매직미러 포럼](https://forum.magicmirror.builders/category/12/show-your-mirror)
* [스마트폰+하프미러](http://mazdah.tistory.com/742): 탁상용 작은 사이즈...  
* [음성처리](http://blog.embian.com/120): 미러필름+유리
* [프레임까지 자작](https://imgur.com/gallery/nFek8)
* [원목거울 샘플들](http://www.moongori.com/goods/small_section?code=001100130003)
* [전신거울 뒷판 보강 참고](http://www.moongori.com/goods/view?no=247476)