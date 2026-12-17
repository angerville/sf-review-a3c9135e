# 출처·근거 기록 (Claude 추가 제작 A4~F5)

## 그림 소재
- A4·B4·E4·F4 배경과 캐릭터·사물 그림: Codex(gpt-6.3-astra, 이미지·에셋 프로필)가 이번 작업용으로 새로 생성. 외부 이미지 사용 없음.
- C4·D4: Python(numpy·Pillow) 코드로 직접 그림.
- F4 휴대폰은 생성된 뒷면 그림이 특정 제품과 닮아 쓰지 않고, 화면 쪽을 코드로 직접 그림.
- 글꼴: NanumSquareRound ExtraBold(제목·후킹 문구), Bahnschrift(F4 날짜 도장). 이 PC에 설치된 글꼴.

## 소리
- 배경음과 효과음은 모두 numpy로 직접 합성. 외부 음원·샘플 사용 없음, 기존 곡 사용 없음.

## 내용 근거
- C4 퀴즈: 정답 B. 위 컵은 오른쪽 아래 배출구로 먼저 빠지고(왼쪽 위 배출구 높이에 닿지 않음), R컵의 바닥 관은 코르크로 막혀 D로 가지 않으며, R컵 중간 배출구가 B로 이어짐. 화면 속 물의 흐름은 같은 규칙으로 계산해 그림.
- D4 변기 물탱크: 레버→체인→플래퍼 열림→배수, 물이 거의 빠지면 플래퍼가 닫힘, 공(부구)이 내려가면 급수 밸브가 열리고 공이 올라오면 닫힘, 보충관이 넘침관으로 물을 보냄. 일반적인 볼탭식(ballcock) 구조를 단순화한 것이며, 이번 작업에서 외부 자료와 대조하지는 않음.
- B4 정리법(시트 세트를 베갯잇에 넣어 보관): 널리 쓰이는 생활 정리법. 안전상 문제 없음. 효과를 실측하지는 않음.
- E4·A4: 창작 이야기.
- F4: 1985년 필름 카메라는 현상·인화를 맡긴 뒤 며칠 뒤에 사진을 받는 연출. 날짜(7월 17일→20일)는 창작.

## 2차 (A5~F5)
- 그림: 6편 모두 Python(numpy·Pillow) 코드로 직접 그림. Codex·외부 이미지 사용 없음. 글꼴은 NanumSquareRound(EB·B), NanumBarunpen(F5 쪽지).
- 소리: 모두 numpy 합성. 외부 음원 없음.
- B5: 겹쳐 낀 유리컵은 안쪽 컵을 차갑게(수축), 바깥 컵을 따뜻하게(팽창) 하면 빠지는 널리 알려진 방법. 끓는 물이 아닌 따뜻한 물로 표현. 직접 실측하지 않음.
- C5: 정답 DOWN. 맞물린 톱니는 매번 방향이 바뀌고(A 시계→B 반시계→C 시계), 같은 축 풀리는 C와 같이 돌고, 꼬인 벨트가 방향을 뒤집고(D 반시계), D→E에서 다시 뒤집혀(E 시계) 드럼에 감긴 줄이 풀리며 양동이가 내려감. 톱니 맞물림 거리는 코드에서 검사함.
- D5: 프리허브의 걸쇠(pawl)·톱니(ratchet) 원리를 단순화. 외부 자료와 대조하지 않음.
- E5·A5: 창작 이야기. F5: 전화번호 555-0192는 가상 번호(555 국번)로 표기.

## 3차 (A6~F8)
- 그림: 18편 모두 Python(numpy·Pillow) 코드로 직접 그림. Codex·외부 이미지 사용 없음. 글꼴은 NanumSquareRound(EB·B), Georgia(F6 사전).
- 소리: 모두 numpy 합성(E8 동물 소리 포함). 외부 음원 없음.
- C6: 정답 30. 꼭짓점에서 나온 선 5개(두 개 고르기 10가지) × 가로선 3개. 코드에서 모든 선 조합을 직접 세어 30인지 검사함.
- C7: 정답 C. 연줄 경로를 처음부터 C로 이어지게 만들고 코드에서 끝점을 검사함.
- C8: 정답 B. 코드에서 B만 목표 도형을 돌린 모양이고, A·C는 거울상, D는 돌려도 뒤집어도 목표와 다른지 검사함.
- D6(토스터 바이메탈), D7(보온병 진공층), D8(물비누 펌프 밸브): 일반적인 구조를 단순화한 것이며 외부 자료와 대조하지 않음.
- B6(그릇 두 개로 마늘 흔들기), B7(나무 주걱으로 끓어 넘침 막기), B8(물 넣은 컵에서 달걀 흔들기): 널리 알려진 생활 요령. 직접 실측하지 않았고 재료 상태에 따라 효과가 다를 수 있음.
- A6~A8, E6~E8: 창작 이야기. F6~F8의 숫자(시간, 12.4GB 등)와 이름(SPACE DOGS, SKY RUNNER, GAME STATION)은 연출용 가상.

## 4차 (G4~K4)
- 그림·소리: 모두 Python 코드로 직접 그리고 합성. 외부 이미지·음원 없음.
- H4 사실 부분(메트로폴리탄 미술관 자료로 확인): 「가나가와 앞바다 파도 아래」는 『후가쿠 36경(Thirty-six Views of Mount Fuji)』 연작의 목판화이며, 이 연작은 1831년 무렵 광고되었다. 새로 수입된 프러시안 블루(베를린 블루)를 쪽빛(인디고)과 겹쳐 찍었다. https://www.metmuseum.org/essays/hokusai-great-wave , https://www.metmuseum.org/about-the-met/conservation-and-scientific-research/conservation-stories/2020/hokusai-great-wave
- H4 창작 부분: "10초 전" 파도가 자라는 장면, 판을 찍는 순서 연출, 그림체는 원작을 단순화한 재해석이다(원작 이미지를 쓰지 않음).
- I4 근거(미국 소방청 USFA): 작은 기름 불은 뚜껑을 밀어 덮고 불을 끄고, 식을 때까지 뚜껑을 둔다. 기름 불에 물을 쓰지 않는다. 불이 크면 밖으로 나가 도움을 요청한다. https://www.usfa.fema.gov/downloads/fief/handouts/fief_cooking_safety_flyer.pdf , https://www.usfa.fema.gov/gallery/pictographs/pictograph34.html . 물을 붓는 장면은 그리지 않고 X 표시만 했다.
- K4: 감자튀김을 아이스크림에 찍는 조합을 보여 주기만 하고 맛을 평가하지 않았다(시식하지 않음).
- G4·J4: 창작.

## 5차 (G5~K5)
- 그림·소리: 모두 Python 코드로 직접 그리고 합성. 외부 이미지·음원 없음.
- H5 사실 부분(시카고 미술관 자료로 확인): 조르주 쇠라 「그랑드자트섬의 일요일 오후」는 1884~86년에 그렸고, 작은 색 점을 찍는 방식(점묘법)으로 완성했으며, 시카고 미술관(Art Institute of Chicago)에 있다. https://www.artic.edu/artworks/27992/a-sunday-on-la-grande-jatte-1884
- H5 창작 부분: "10초 전" 사람들이 자리로 걸어오는 장면, 점이 나타나는 연출, 그림체는 원작을 단순화한 재해석이다(원작 이미지를 쓰지 않음).
- I5 근거(미국 질병통제예방센터 CDC, 연방재난관리청 FEMA): 흔들리면 엎드리고(Drop) 튼튼한 탁자 밑에서 머리와 목을 가리고(Cover) 흔들림이 멈출 때까지 꽉 잡는다(Hold On). 문틀은 안전한 곳이 아니다. 실내에 있으면 밖으로 뛰어나가지 않는다. https://www.cdc.gov/earthquakes/safety/stay-safe-during-an-earthquake.html , https://www.ready.gov/earthquakes (FEMA 운영, 실내에 있으면 밖으로 뛰지 말고 문틀을 피하라고 안내)
- K5 사실 부분: 미국 버몬트주는 1999년 법(1 V.S.A. § 512)으로 애플파이를 주 파이로 정했고, 우유·체더치즈(1/2온스 이상)·바닐라 아이스크림 가운데 하나를 곁들이도록 "성의 있게 노력"하라고 적었다. https://legislature.vermont.gov/statutes/section/01/011/00512 , https://statesymbolsusa.org/node/608 . 맛은 평가하지 않았다(시식하지 않음). 밀·유제품이 들어가는 음식이다.
- G5·J5: 창작.

## 6차 (G6~K6)
- 그림·소리: 모두 Python 코드로 직접 그리고 합성. 외부 이미지·음원 없음.
- H6 사실 부분(마우리츠하위스 미술관 자료로 확인): 요하네스 베르메르 「진주 귀고리를 한 소녀」는 1665년경 작품이고, 실제 인물의 초상화가 아니라 상상 인물을 그린 '트로니(tronie)'이며, 헤이그 마우리츠하위스 미술관에 있다. 머릿수건의 파란색에 울트라마린 안료를 많이 썼다(2020년 연구). https://www.mauritshuis.nl/en/our-collection/artworks/670-girl-with-a-pearl-earring , https://mauritshuis.nl/en/our-collection/restoration-and-research/closer-to-vermeer-and-the-girl/girl-with-a-blog/blue-pigment-girl-with-a-pearl-earring-vermeer
- H6 창작 부분: "10초 전" 누군가 불러 소녀가 돌아보는 장면, 그림체는 원작을 단순화한 재해석이다(원작 이미지를 쓰지 않음). 진주 장면에는 사실 주장을 넣지 않았다.
- I6 근거(미국 해양대기청 NOAA, 국립기상청 NWS): 이안류는 사람을 바다 쪽으로 끌고 간다. 거슬러 헤엄치지 말고 침착하게 떠서 힘을 아끼고, 해변과 나란히 헤엄쳐 빠져나온 뒤 비스듬히 해변으로 돌아온다. 빠져나오기 어려우면 해변을 보고 손을 흔들며 도움을 청한다. 안전요원이 있는 해변이 가장 안전하다. https://www.noaa.gov/jetstream/ocean/rip-currents/rip-current-safety , https://www.nhc.noaa.gov/rip-currents/survive.html . 위에서 내려다본 도식으로만 그렸다.
- K6 사실 부분: 하와이안 피자는 1962년 캐나다 온타리오주 채텀의 새틀라이트 식당에서 샘 파노풀로스가 처음 만들었다고 널리 알려져 있다(본인 주장에 근거하므로 "credited"로 표현). https://www.thecanadianencyclopedia.ca/en/article/hawaiian-pizza , https://www.cbc.ca/1.4155044 . 맛은 평가하지 않았다(시식하지 않음).
- G6·J6: 창작.

## 7차 (G7~K7)
- 그림·소리: 모두 Python 코드로 직접 그리고 합성. 외부 이미지·음원 없음.
- H7 사실 부분(마르모탕 모네 미술관·메트로폴리탄 미술관 자료로 확인): 클로드 모네 「인상, 해돋이」는 르아브르 항구를 그린 그림으로 마르모탕 모네 미술관(파리)에 있다(소장처 표기 1872년, 일부 자료는 1873년으로 봄). 1874년 첫 인상주의 전시에 나왔고, 비평가가 제목의 "인상"을 비꼬면서 "인상주의"라는 이름이 붙었다. https://www.marmottan.fr/en/notice/4014 , https://www.metmuseum.org/toah/hd/imml/hd_imml.htm
- H7 창작 부분: "10초 전" 해가 떠오르고 배가 움직이는 장면, 붓 터치로 바뀌는 연출, 신문 그림은 상징 표현이다(원작 이미지를 쓰지 않음).
- I7 근거(미국 질병통제예방센터 CDC): 낯선 개가 다가오면 가만히 있고 침착하게, 개의 눈을 똑바로 보지 않는다. 개에게서 뛰어 달아나거나 소리치지 않는다. 모르는 개에게 다가가지 않는다. https://www.cdc.gov/healthy-pets/about/dogs.html , https://www.cdc.gov/natural-disasters/psa-toolkit/staying-safe-around-dogs.html . 물거나 쫓는 장면은 그리지 않았다.
- K7 사실 부분: 콜롬비아 보고타에는 뜨거운 초콜릿에 치즈를 넣어 먹는 전통(chocolate santafereño)이 있다. https://bogota.gov.co/en/node/78874 , https://festival.si.edu/blog/2011/colombia-recipe-of-the-day-onces-santaferenos/ . 맛은 평가하지 않았다(시식하지 않음). 유제품이 들어가는 음식이다.
- G7·J7: 창작.

## 8차 (G8~K8)
- 그림·소리: 모두 Python 코드로 직접 그리고 합성. 외부 이미지·음원 없음.
- H8 사실 부분(레이크스미술관 관련 자료로 확인): 렘브란트 「야간 순찰」은 1642년 작품으로 암스테르담 레이크스미술관에 있다. 원래 밤 장면이 아니며, 어두워진 니스와 때가 쌓여 밤처럼 보이게 되었다. 1715년 암스테르담 시청으로 옮길 때 벽에 맞추려고 네 변이 잘렸다. https://artsandculture.google.com/story/cwXR16Hnd0PwSQ , https://www.smithsonianmag.com/smart-news/lead-base-layer-discovered-in-rembrandt-the-night-watch-180983487/ , https://www.theartnewspaper.com/2019/02/19/trimmed-splashed-and-slashed-the-anatomy-of-rembrandts-the-night-watch
- H8 창작 부분: "10초 전" 행진 준비 장면, 니스가 어두워지고 닦이는 연출, 잘린 띠 표현은 상징이다(원작 이미지를 쓰지 않음).
- I8 근거(미국 국립공원관리청 NPS 주니어 레인저 "Hug-a-Tree" 안내): 길을 잃으면 가까운 나무 하나를 골라 그 곁에 머문다. 호루라기를 분다(목소리는 멀리 가지 않는다). https://www.nps.gov/articles/000/junior-ranger-my-favorite-tree.htm . 위험한 행동은 재연하지 않았다.
- K8 사실 부분: 멕시코에서는 과일에 칠리·라임·소금을 뿌려 먹는 것이 인기 간식이다. https://mexiconewsdaily.com/lifestyle/food/botanas-unpackaged-a-peek-into-mexicos-snacking-culture/ , https://www.saveur.com/tajin-chili-lime-powder-salsa/ . 맛은 평가하지 않았다(시식하지 않음). 고추가 들어가 매울 수 있다.
- G8·J8: 창작.

## 9차 (A9~F9)
- 그림·소리: 모두 Python 코드로 직접 그리고 합성. 외부 이미지·음원 없음.
- A9·E9·F9: 창작.
- B9: 납작한 뚜껑 두 개 사이에 방울토마토를 넣고 위 뚜껑을 손바닥으로 누른 채 칼을 틈으로 수평으로 밀어 한 번에 자르는 흔한 주방 방법. 손은 위 뚜껑 위에만 두고 칼날은 수평으로 유지(영상에 표시). 실제로 시연·계측하지 않았다.
- C9: 정답 D. 미로는 고정된 난수로 만들고, 치즈에서 너비 우선 탐색으로 닿는 입구가 D 하나뿐인지 코드(assert)로 확인했다.
- D9 근거: 손 깡통따개는 깡통 테두리를 톱니 바퀴(이송 바퀴)와 원형 날 사이에 끼우고, 손잡이를 쥐면 날이 뚜껑을 뚫고, 손잡이(열쇠)를 돌리면 깡통이 돌아가며 날이 잘라 나간다. https://sciencing.com/mechanism-description-of-a-manual-can-opener-12587926.html , https://engineerfix.com/what-are-the-main-parts-of-a-can-opener/

## 9차 (G9~K9)
- 그림·소리: 모두 Python 코드로 직접 그리고 합성. 외부 이미지·음원 없음.
- G9·J9: 창작.
- H9 사실 부분(빈 미술사 박물관·Google Arts & Culture 자료로 확인): 피터르 브뤼헐(아버지) 「눈 속의 사냥꾼」은 1565년 작으로 빈 미술사 박물관(Kunsthistorisches Museum)에 있다. 안트베르펜의 니클라스 용엘링크가 주문한 한 해의 때를 그린 연작 중 하나로, 연작 가운데 1점은 사라지고 5점이 남았으며 그중 3점이 빈에 있다. 박물관은 지친 개들과 창에 매달린 여우 한 마리를 설명한다. https://www.khm.at/en/objectdb/detail/327/ , https://artsandculture.google.com/asset/hunters-in-the-snow-winter/WgFmzFNNN74nUg
- H9 창작 부분: "10초 전" 사냥꾼이 걸어오는 움직임, 액자·연작 칸의 색면 그림은 상징 표현이다(원작 이미지를 쓰지 않음, 다른 연작 그림은 색으로만 표시).
- I9 근거(미국 소방청 USFA 그림 안내, 시 소방서 안내): 옷에 불이 붙으면 뛰지 않는다(바람이 불을 키움). 멈추고, 바닥에 엎드려 손으로 얼굴을 가리고, 불이 꺼질 때까지 구른다. https://www.usfa.fema.gov/gallery/pictographs/stop-drop-roll.html , https://phoenix.gov/fire/safety-information/fire-safety/stopdroproll , https://www.sanjoseca.gov/your-government/departments-offices/fire-department/public-education/fire-prevention/stop-drop-roll , https://www.tn.gov/commerce/news/2016/7/19/state-fire-marshal-children-often-get-confused-about-stop-drop-and-roll.html . 화상은 찬물로 식히고 어른에게 알린다: https://fire.nsw.gov.au/page.php?id=311 . 뛰는 장면은 그리지 않고 X 표시된 선택지로만 보여 줬다.
- K9 사실 부분: 브라질에서는 아보카도를 우유·설탕과 갈아 단 음료(vitamina de abacate)로 먹는 일이 흔하다. https://www.tudogostoso.com.br/receita/85951-vitamina-de-abacate.html , https://app.ckbk.com/recipe/braz95558c05s001ss001r013/doce-de-abacate . 맛은 평가하지 않았다(시식하지 않음). 우유가 들어간다.

## 10차 (A10~K10)
- 그림·소리: 모두 Python 코드로 직접 그리고 합성. 외부 이미지·음원 없음.
- A10·E10·F10·G10·J10: 창작.
- B10: 도마 밑에 젖은 키친타월이나 행주를 깔아 미끄럼을 막는 흔한 주방 방법. 실제로 시연·계측하지 않았다.
- C10: 멜론+사과=배 2개, 배=사과 3개 → 멜론=사과 5개. 코드에서 배 1~29개, 멜론 1~59개 범위를 전수 대입해 답이 하나(5)뿐임을 assert로 확인.
- D10: V브레이크의 일반 구조(레버→케이블→두 팔→패드가 림을 집음)를 단순화한 그림. 외부 자료로 따로 확인하지 않았고 실물 계측도 하지 않았다.
- H10 사실 부분(오르세 미술관 소장품 기록·Smarthistory): 장프랑수아 밀레 「이삭 줍는 여인들(Des glaneuses)」, 1857년, 캔버스에 유화, 83.5×110 cm, 오르세 미술관(RF 592). 이삭줍기는 추수 뒤 남은 곡식을 줍는 일이며, 그림 뒤쪽에 말 탄 감독관이 있다. https://www.musee-orsay.fr/es/artistes/oeuvres/157734/D , https://smarthistory.org/?p=2522
- H10 창작 부분: "10초 전" 세 여인이 걸어 들어와 허리를 굽히는 움직임, 짐수레 이동, 인물·건초더미의 단순화된 모양(원작 이미지를 쓰지 않음).
- I10 근거(미네소타 자연자원부, 콜로라도 공원야생동물청, 영국 소방서·RLSS UK): 얼음 위로 나가지 않는다(구하러 간 사람도 빠질 수 있음). 도움을 외치고 신고한다. 물가에서 엎드려 막대·나뭇가지로 내밀고, 닿지 않으면 밧줄이나 뜨는 물건을 던진다. 그래도 안 되면 도움을 부르러 간다. 얼음에 빠지는 순간과 얼음 위로 들어가는 행동은 보여 주지 않음(X 카드로만 표시). https://dnr.state.mn.us/safety/ice/saving.html , https://cpw.state.co.us/learn/Pages/SurvivalIceSafety.aspx , https://www.cheshirefire.gov.uk/your-safety/water-safety/ice-safety , https://essex-fire.gov.uk/winter-water-safety , https://www.rlss.org.uk/News/the-dangers-of-frozen-water
- K10 사실 부분: 달걀 커피(cà phê trứng)는 하노이의 이름난 음료로, 달걀노른자를 설탕·연유와 거품 내어 커피 위에 올린다. 기원은 카페 장(Café Giảng) 측 주장(1946년 우유가 부족할 때 응우옌 반 장이 만들었다)으로 소개했고, 독립 기록으로는 확인하지 못했다. 맛 단정 없음, 달걀·우유 포함 표시. https://www.mentalfloss.com/food/coffee/vietnamese-egg-coffee-origin , https://vietcetera.com/en/the-history-of-egg-coffee , https://www.foodrepublic.com/1737174/vietnamese-egg-coffee-history/

## 11차 (A11~K11)
- 그림·소리: 모두 Python 코드로 직접 그리고 합성. 외부 이미지·음원 없음. Codex 이미지 생성은 쓰지 않음.
- A11·E11·F11·G11·J11: 창작. (A11의 펭귄이 줄지어 자리를 바꾸는 모습은 실제 무리 행동을 단순화한 창작 표현이다.)
- B11: 믹서에 따뜻한 물과 주방세제를 넣고 돌려 씻는 흔한 주방 방법. 손이 칼날 근처로 가지 않게 연출. 실제로 시연·계측하지 않았다.
- C11: 계단 모양(2-2-2) 전개도. 코드에서 정육면체를 전개도 위로 굴려 각 칸이 닿는 면을 계산해 별의 맞은편이 하트임을 assert로 확인. 같은 접기 코드로 십자 전개도(위·아래, 왼쪽·오른쪽, 가운데·꼬리가 맞은편)도 assert로 검사.
- D11 근거: 핀 텀블러 자물쇠는 스프링이 드라이버 핀·키 핀을 눌러 플러그와 몸통 경계(시어 라인)를 막고, 맞는 열쇠의 홈이 모든 핀의 경계를 시어 라인에 맞추면 플러그가 돈다. 핀 높이·홈 모양은 단순화. https://en.wikipedia.org/wiki/Pin_tumbler_lock
- H11 사실 부분(암스테르담 국립미술관 소장품 기록): 요하네스 페르메이르 「우유 따르는 여인」, 1660년경, 캔버스에 유화, 45.5×41 cm, 소장 번호 SK-A-2344. https://www.rijksmuseum.nl/en/collection/SK-A-2344
- H11 창작 부분: "10초 전" 걸어 들어와 주전자를 드는 움직임, 인물·사물의 단순화된 모양(원작 이미지를 쓰지 않음).
- I11 근거(Technical Safety BC, 뉴욕시 건물국, Otis): 엘리베이터에 갇히면 문을 억지로 열거나 천장 구멍으로 나가지 않는다(엘리베이터가 다시 움직일 수 있음). 비상벨·도움 버튼이나 전화로 알리고, 침착하게 안에서 구조대를 기다린다. 문을 여는 행동은 X 카드로만 표시. https://blog.technicalsafetybc.ca/stuck-elevator-3-things-you-must-know , https://www.nyc.gov/site/buildings/tenant/elevator-issues.page , https://www.otis.com/en/us/w/5-steps-to-take-if-your-elevator-stops
- K11 사실 부분: 감자칩을 빵 사이에 넣은 크리스프 샌드위치는 영국·아일랜드에서 흔하며 crisp butty 등으로도 부른다. 기원은 확실하지 않아 다루지 않음. 맛 단정 없음, 밀·우유 포함 표시. https://en.wikipedia.org/wiki/Crisp_sandwich , https://www.mashed.com/1333566/origin-story-potato-chips-sandwiches

## 12차 (A12~K12)
- 그림·소리: 모두 Python 코드로 직접 그리고 합성. 외부 이미지·음원 없음. Codex 이미지 생성은 쓰지 않음.
- A12·E12·F12·G12·J12: 창작. (F12의 전화번호 555-0123은 가상 번호다.)
- B12: 숟가락 가장자리로 생강 껍질을 긁어내는 흔한 주방 방법. 실제로 시연·계측하지 않았다.
- C12: 거울은 좌우를 뒤집으므로 바늘 각도 a가 360-a로 바뀐다. 실제 시각 = 12:00 - 보이는 시각. 코드에서 4:35를 뒤집은 바늘 각도가 7:25와 일치함을 assert로 확인.
- D12 근거: 우산은 러너가 대를 따라 올라가면 살대(스트레처)가 우산살을 밀어 펴고, 스프링 걸쇠가 러너를 걸어 고정한다. 길이·각도는 단순화(살대 길이가 일정하도록 계산). https://www.hunker.com/13403744/how-to-make-a-japanese-umbrella , https://patents.google.com/patent/US855142A/en
- H12 사실 부분(시카고 미술관 소장품 기록): 귀스타브 카유보트 「파리의 거리, 비 오는 날」, 1877, 캔버스에 유화, 212.2×276.2 cm, 소장 번호 1964.336. https://www.artic.edu/artworks/20684/paris-street-rainy-day
- H12 창작 부분: "10초 전" 걸어오는 움직임과 빗줄기, 인물·건물의 단순화된 모양(원작 이미지를 쓰지 않음), 크기 비교용 1.7 m 사람 그림.
- I12 근거: 말벌·벌이 가까이 오면 손으로 치거나 팔을 휘두르지 말고 침착하게 천천히 자리를 피한다(NHS 인용 기사, 샌버너디노 카운티 보건국, 영국 해충방제협회). 쏘인 뒤 숨쉬기 힘들거나 얼굴·목이 부으면 바로 응급 신고(NHS 111 Wales). 손으로 치는 행동은 X 카드로만 표시. https://www.sbcounty.gov/uploads/dph/EHS/Programs/Vector/bee-and-wasp-safety-tips.pdf , https://www.iflscience.com/plants-and-animals/heres-what-to-do-if-attacked-by-swarm-wasps-bees/ , https://bpca.org.uk/news-and-blog/pest-watch/page-3/-how-to-identify-things-that-go-buzz-and-striped-flying-insects/275314 , https://111.wales.nhs.uk/insectbitesandstings/
- K12 사실 부분: 빵에 초콜릿·올리브유·소금을 올린 pa amb xocolata(oli i sal)는 카탈루냐의 전통 간식이다. 정확한 기원은 확실하지 않아 다루지 않음. 맛 단정 없음, 밀 포함·일부 초콜릿 우유·대두 표시. https://grantourismotravels.com/afternoon-chocolate-delight- , https://reportergourmet.com/en/news/7094-ferran-adria-reveals-his-recipe-with-only-3-ingredients-bread-olive-oil-and-chocolate
