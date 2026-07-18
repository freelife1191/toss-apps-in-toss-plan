이제 충분한 정보를 수집했으므로 사용자의 질문에 대한 포괄적인 답변을 작성하겠습니다.

## AI 앱 개발을 위한 무료/비용 최소화 아키텍처 가이드

AI 앱 개발에서 서버비용을 최소화하면서 효율적인 서비스를 구축하는 방법은 2025년 개발 트렌드에서 매우 중요한 주제입니다. OpenRouter, LiteLLM, 그리고 직접 LLM API 연동 등 각 접근법의 장단점과 최적 사용 사례를 상세히 분석하겠습니다.

### OpenRouter vs LiteLLM: 핵심 비교

**OpenRouter의 특징**

OpenRouter는 완전 관리형 클라우드 서비스로, 50개 이상의 LLM 제공업체에서 300개 이상의 모델에 대한 즉각적인 액세스를 제공합니다. 가장 큰 장점은 인프라 관리가 전혀 필요 없다는 점입니다. 설정 시간은 단 몇 분이며, 단일 API 키로 모든 모델에 접근할 수 있습니다.[1][2][3]

비용 구조는 기본 API 사용료에 5~5.5%의 플랫폼 수수료가 추가되는 방식입니다. 예를 들어, 월 1,000만 토큰을 처리하는 경우 기본 비용 1,000달러에 50~55달러의 플랫폼 수수료가 추가됩니다. OpenRouter는 DeepSeek V3와 같은 일부 모델을 무료로 제공하며, 신규 모델을 할인된 가격으로 제공하는 경우가 많습니다.[4][5][6][7]

**LiteLLM의 특징**

LiteLLM은 오픈소스 LLM 게이트웨이로, 100개 이상의 모델을 지원하는 자체 호스팅 솔루션입니다. 설치 및 구성이 필요하지만, 완전한 제어와 데이터 프라이버시를 제공합니다. 플랫폼 수수료가 없어 기본 제공업체 요금만 지불하면 됩니다.[2][3][6]

그러나 인프라 비용(월 100~400달러)과 운영 인력이 필요합니다. 엔터프라이즈 버전은 연간 30,000달러의 라이선스 비용이 발생합니다.[6]

### 각 아키텍처의 최적 사용 사례

**OpenRouter를 선택해야 하는 경우**

- 스타트업이나 프로토타입 개발 단계[3]
- 빠른 출시가 필요한 MVP 프로젝트[1]
- 변동성이 큰 트래픽 패턴[3]
- 소규모 팀으로 인프라 관리 부담을 피하고 싶은 경우[3]
- 월 1,000만 토큰 미만의 중간 규모 사용량[6]

**LiteLLM을 구축해야 하는 경우**

- 엔터프라이즈급 대규모 트래픽(월 1,000만 토큰 이상)[6]
- 민감한 데이터 처리로 인한 높은 컴플라이언스 요구사항[2][3]
- 완전한 커스텀 라우팅 로직이 필요한 경우[8][3]
- 자체 인프라 관리 역량이 있는 조직[3]
- 규제된 산업(의료, 금융 등)에서 데이터가 외부 서버를 거치면 안 되는 경우[3]

**LiteLLM 서버 구성 전략: 공통 vs 개별**

공통 LiteLLM 서버 구축이 대부분의 경우 더 효율적입니다. 주요 이유는 다음과 같습니다:[9][8]

**공통 서버의 장점**
- Redis를 통한 여러 인스턴스 간 RPM/TPM 공유로 속도 제한 효율적 관리[10][8]
- 중앙 집중식 모니터링 및 비용 추적[11][8]
- 프로젝트/팀/키별 고급 예산 관리[12][3]
- 인프라 비용 절감 및 운영 효율성[9]
- 로드 밸런싱 및 자동 장애 조치[8][9]

**개별 서버가 필요한 경우**
- 각 앱의 SLA 요구사항이 크게 다른 경우
- 규제/컴플라이언스로 인한 완전한 격리 필요[3]
- 특정 앱에 대한 전용 성능 보장이 필요한 경우

LiteLLM은 라우팅 전략으로 simple-shuffle(기본), least-busy, latency-based, cost-based 등을 제공하며, Redis를 통해 여러 배포 간 사용량을 추적합니다.[8][9]

### OpenRouter/LiteLLM 없이 간단한 아키텍처로 개발 가능한 경우

많은 AI 앱은 추가 레이어 없이 직접 LLM API 통합으로 충분히 개발 가능합니다:[13][14]

**직접 API 연동이 적합한 경우**
- 단일 모델만 사용하는 경우(예: Claude만 또는 Gemini만)[14][15]
- 간단한 챗봇이나 텍스트 생성 앱[14]
- 프로토타입이나 소규모 개인 프로젝트[16][17]
- 장애 조치나 로드 밸런싱이 필요 없는 경우[13]
- 트래픽이 예측 가능하고 낮은 경우[13]

**무료/저비용 직접 API 옵션 (2025년)**

1. **Google AI Studio (Gemini)**: 완전 무료 액세스, 60 RPM, 월 100만 토큰까지 제공[17][18][16]
2. **DeepSeek API**: 극도로 저렴한 가격($0.27/1M 입력 토큰, $1.10/1M 출력 토큰), 무료 데모 제공[19][18]
3. **Anthropic Claude**: 대학생 대상 무료 크레딧 프로그램, 무료 티어 제공(제한적 사용)[20][21][14]
4. **Groq**: 일일 100만 무료 토큰, 초당 300 토큰 이상의 빠른 속도[18][17]
5. **Together AI**: 25달러 무료 크레딧[17]
6. **Hugging Face**: 300개 이상 모델 무료 액세스[16][17]

### 무료/최소 비용 AI 앱 개발 아키텍처 (2025년 트렌드)

**프론트엔드 레이어**

React Native를 사용한 크로스 플랫폼 개발이 가장 비용 효율적입니다. 토스는 React Native를 활용해 WebView의 제약을 극복하고 생산성을 크게 향상시켰습니다. 주요 장점:[22][23][24][25][26]
- 단일 코드베이스로 iOS/Android 지원[23][24]
- 빠른 개발 사이클과 핫 리로딩[24][23]
- 마이크로 프론트엔드 아키텍처로 독립적 배포 가능[25]

PWA(Progressive Web App) 접근도 오프라인 우선 아키텍처로 서버 비용을 줄일 수 있습니다.[27][28]

**백엔드 레이어 (서버리스 우선)**

완전 무료 또는 최소 비용으로 운영 가능한 옵션들:

1. **AWS Lambda**: 월 100만 요청 무료, 400,000 GB-초 컴퓨팅 시간[29][30]
2. **Cloudflare Workers AI**: 매우 관대한 무료 티어, 50개 이상 오픈소스 모델, 서버리스 GPU[31][32][33]
3. **Vercel**: Next.js 앱에 최적화, 무료 티어는 100GB 대역폭/월, 100,000 서버리스 함수 호출[34][35][36]
4. **Firebase**: 1GB 스토리지, 월 200만 Cloud Functions 호출, 10k MAU 무료[37][38][39]
5. **Supabase**: 500MB 데이터베이스, 1GB 파일 스토리지, 10k MAU 무료[40][41][42]

**비용 최적화 아키텍처 패턴**

**패턴 1: 하이브리드 아키텍처**
- 핵심 LLM 추론을 모놀리식 서비스로 실행하여 효율성 최대화[13]
- 보조 기능(캐싱, 분석)은 마이크로서비스로 독립적 확장[13]
- 민감한 데이터는 온프레미스, 일반 작업은 클라우드 처리로 비용 35% 절감 가능[13]

**패턴 2: 서버리스 AI 파이프라인**
- Lambda/Cloud Functions로 이벤트 기반 처리[43][44]
- S3/R2 + CDN으로 정적 자산 제공[44][33]
- DynamoDB/Firestore 같은 NoSQL로 pay-per-use 모델[43]
- 유휴 시간에는 비용이 0으로 축소[45][46]

**패턴 3: 엣지 컴퓨팅**
- Cloudflare Workers로 사용자에게 가까운 곳에서 AI 실행[32][33]
- 지연 시간 최소화 및 대역폭 비용 절감[32]

### AI 앱 수익화 전략

**광고 기반 수익화**

Google AdMob을 React Native에 통합하는 것이 가장 일반적입니다:[47][48][49]
- **배너 광고**: 지속적인 노출로 안정적 수익[50]
- **전면 광고**: 자연스러운 전환 시점에 표시, 높은 수익률[50]
- **리워드 광고**: 사용자가 보상을 위해 시청, 4.5배 높은 인앱 구매 전환율[50]
- **네이티브 광고**: 앱 콘텐츠에 자연스럽게 통합[51]

AppLovin과 AdMob 중재를 결합하면 최대 수익 가능.[49]

**인앱 구매 (IAP)**

AI를 활용한 개인화된 제안으로 전환율 향상:[52][51]
- 사용자 행동 기반 타이밍 최적화[52]
- 동적 가격 책정으로 수익과 만족도 균형[51]
- 토스 결제위젯/브랜드페이를 React Native에 연동 가능[53]

**구독 모델**

무료 체험 + 프리미엄 기능으로 반복 수익 창출:[51]
- AI 기반 맞춤형 구독 제안[51]
- 실시간 가격 분석으로 수요에 따라 조정[51]

### React Native OTA 업데이트 비용 최적화

코드푸시는 앱 스토어 승인 없이 JavaScript 번들을 즉시 업데이트할 수 있어 개발 속도를 크게 향상시킵니다. Microsoft CodePush가 2025년 3월 종료됨에 따라 대안이 필요합니다.[54][55][56][25]

**Expo EAS Updates (권장)**
- **무료 티어**: 월 1,000 MAU, 100 GiB 대역폭[57][58][59]
- 빌드 제한 초과 시 대기열에 추가되지만 추가 비용 없음[58]
- 서버리스 아키텍처로 운영 부담 없음[57]
- 프로덕션 플랜($29/월)으로 업그레이드 가능[60]

**자체 호스팅 OTA**
- S3/R2 + CloudFront/CDN으로 구성[61]
- 초기 인프라 비용이 높지만 대규모 트래픽에서 비용 효율적[61]
- API, 데이터베이스, 스토리지, CDN 비용 고려 필요[61]

토스는 자체 마이크로 프론트엔드 아키텍처로 서비스별 JavaScript 번들을 독립적으로 배포하여 1초 만에 업데이트를 완료합니다.[25]

### 최신 AI 앱 개발 기술 스택 (2025년)

**무료/최소 비용 스택 (스타트업/MVP)**

```
프론트엔드: React Native + Expo
백엔드: Vercel Edge Functions / Firebase Functions
데이터베이스: Supabase (무료 티어)
LLM: Google AI Studio (Gemini) 또는 DeepSeek 직접 API
벡터 DB: Pinecone Starter (무료)
인증: Clerk / Supabase Auth
OTA: Expo EAS Updates (무료)
호스팅: Vercel / Netlify (무료)
수익화: AdMob + AppLovin
월 비용: $0 ~ $50
```

**확장 가능한 중규모 스택**

```
프론트엔드: React Native + 토스 앱인토스
백엔드: Next.js API Routes + Cloudflare Workers
데이터베이스: Supabase Pro
LLM 게이트웨이: OpenRouter
벡터 DB: Pinecone / Qdrant
인증: Auth0 / Clerk
OTA: Expo EAS Production
CDN: Cloudflare
수익화: AdMob + IAP + 구독
월 비용: $50 ~ $500
```

**엔터프라이즈 스택**

```
프론트엔드: React Native (마이크로 프론트엔드)
백엔드: AWS Lambda / EKS + Kubernetes
데이터베이스: Supabase Enterprise / AWS RDS
LLM 게이트웨이: LiteLLM (자체 호스팅)
벡터 DB: Weaviate / Databricks
인증: Auth0 Enterprise
모니터링: Datadog / New Relic
CDN: CloudFront / Cloudflare Enterprise
월 비용: $500 ~ $5,000+
```

### 토스 앱인토스 활용 전략

토스 앱인토스는 토스 앱 내에서 경량 앱을 실행할 수 있는 플랫폼입니다. AI 앱 개발 시 다음과 같은 이점이 있습니다:

- 별도 앱 스토어 배포 없이 토스 사용자에게 즉시 제공[25]
- React Native 기반으로 빠른 개발 및 업데이트[26][25]
- 토스 플랫폼의 인증/결제 시스템 활용 가능[62][53]
- 마이크로 프론트엔드로 독립적 배포 및 운영[25]

### 핵심 권장사항

1. **초기 단계**: Google AI Studio나 DeepSeek 직접 API + Vercel/Firebase 서버리스 + Expo로 완전 무료 시작[34][16][17]

2. **성장 단계**: 트래픽이 증가하면 OpenRouter로 전환하여 여러 모델 액세스 및 자동 장애 조치 활용[1][3]

3. **대규모 단계**: 월 1,000만 토큰 이상이면 LiteLLM 자체 호스팅 검토하여 플랫폼 수수료 절감[9][6]

4. **수익화**: 광고(AdMob) + 인앱 구매 + 구독 하이브리드 모델로 다양한 수익원 확보[49][50]

5. **OTA**: Expo EAS Updates 무료 티어로 시작, 필요시 프로덕션 플랫으로 업그레이드[58][57]

6. **모니터링**: 비용 알림 설정하여 예상치 못한 청구 방지[43][34]

이러한 접근법을 통해 초기에는 거의 무료로 AI 앱을 개발하고, 사용자가 증가함에 따라 점진적으로 비용 효율적인 아키텍처로 확장할 수 있습니다.[63][64][65]

[1](https://www.reddit.com/r/ChatGPTCoding/comments/1fdwegx/eli5_how_does_openrouter_work/)
[2](https://www.truefoundry.com/blog/litellm-vs-openrouter)
[3](https://denshub.com/en/choosing-llm-gateway/)
[4](https://www.reddit.com/r/SillyTavernAI/comments/1jmakab/why_does_people_use_openrouter_so_much/)
[5](https://www.toolify.ai/ko/ai-news-kr/openrouter-llm-3774121)
[6](https://xenoss.io/blog/openrouter-vs-litellm)
[7](https://www.helicone.ai/blog/top-llm-gateways-comparison-2025)
[8](https://docs.litellm.ai/docs/proxy/load_balancing)
[9](https://www.technofy.io/blog/implementing-litellm-proxy-on-aws-ecs-optimizing-quotas-and-ensuring-high-availability)
[10](https://docs.litellm.ai/docs/proxy/deploy)
[11](https://dev.to/yigit-konur/comprehensive-litellm-configuration-guide-configyaml-with-all-options-included-3e65)
[12](https://www.datacamp.com/tutorial/litellm)
[13](https://latitude-blog.ghost.io/blog/5-patterns-for-scalable-llm-service-integration/)
[14](https://www.cometapi.com/how-to-get-claude-free-api/)
[15](https://zuplo.com/learning-center/anthropic-api)
[16](https://www.eesel.ai/blog/free-ai-api)
[17](https://madappgang.com/blog/best-free-ai-apis-for-2025-build-with-llms-without/)
[18](https://intelligentwebdevelopers.com/web-development/best-free-llm-api-services-for-ai-agents-in-2025-complete-developer-guide/)
[19](https://www.byteplus.com/en/topic/386174)
[20](https://www.claudelog.com/faqs/claude-ai-is-free/)
[21](https://apidog.com/blog/how-to-use-claude-api-key-for-free-in-2025/)
[22](https://blog.stackademic.com/architecture-pattern-for-react-native-applications-906fff65ebf8)
[23](https://www.linkedin.com/pulse/mastering-react-native-app-architecture-scalable-approach-chohra-bmr2e)
[24](https://javascript.plainenglish.io/creating-scalable-apps-with-modular-architecture-in-react-native-%EF%B8%8F-44c9206e7a9f)
[25](https://toss.tech/article/react-native-2024)
[26](https://toss.im/slash-23/session-detail/A1-4)
[27](https://shivlab.com/blog/offline-first-pwas-with-react-native/)
[28](https://www.aalpha.net/blog/offline-app-architecture-building-offline-first-apps/)
[29](https://aws.amazon.com/pm/lambda/)
[30](https://aws.amazon.com/lambda/pricing/)
[31](https://developers.cloudflare.com/workers-ai/)
[32](https://www.cloudflare.com/developer-platform/products/workers-ai/)
[33](https://workers.cloudflare.com/solutions/ai)
[34](https://focusreactive.com/when-to-host-on-vercel-and-when-not/)
[35](https://vercel.com/frameworks/nextjs)
[36](https://kontent.ai/blog/comparison-of-jamstack-hosting-platforms-for-next-js/)
[37](https://dev.to/iredox10/exploring-firebases-free-tier-how-much-can-you-get-for-free-3971)
[38](https://firebase.google.com/pricing)
[39](https://firebase.google.com/docs/hosting)
[40](https://uibakery.io/blog/supabase-pricing)
[41](https://blog.logto.io/supabase-ai-limitation)
[42](https://supabase.com/pricing)
[43](https://docs.aws.amazon.com/prescriptive-guidance/latest/agentic-ai-serverless/designing-serverless-ai-architectures.html)
[44](https://aws.amazon.com/blogs/compute/serverless-generative-ai-architectural-patterns/)
[45](https://247labs.com/serverless-architecture-in-2025/)
[46](https://dev.to/nick_thompson/build-your-next-web-app-using-aws-free-tier-services-without-breaking-the-bank-1n5)
[47](https://www.designersx.us/how-to-implement-admob-ads-in-react-native-admob/)
[48](https://blog.openreplay.com/setting-up-google-admob-ads-with-react-native/)
[49](https://www.creolestudios.com/monetizing-react-native-app-with-admob-and-applovin/)
[50](https://anymindgroup.com/blog/the-secret-behind-top-apps-monetization-strategies/)
[51](https://triare.net/insights/application-monetization/)
[52](https://openforge.io/ai-mobile-app-monetization/)
[53](https://be-a-weapon.tistory.com/entry/React-Native%EC%97%90%EC%84%9C-%ED%86%A0%EC%8A%A4-%EA%B2%B0%EC%A0%9C%EC%9C%84%EC%A0%AF-%EB%B8%8C%EB%9E%9C%EB%93%9C%ED%8E%98%EC%9D%B4-SDK-%EC%97%B0%EB%8F%99%ED%95%98%EA%B8%B0)
[54](https://velog.io/@cji3604/Toss-SLASH-22-%EB%AF%B8%EC%B9%9C-%EC%83%9D%EC%82%B0%EC%84%B1%EC%9D%84-%EC%9C%84%ED%95%9C-React-Native)
[55](https://subramanyarao.hashnode.dev/react-native-ota-updates-strategies-after-microsoft-codepush-ends)
[56](https://www.reddit.com/r/reactnative/comments/1i16r9m/how_are_you_handling_ota_updates_in_react_native/)
[57](https://docs.expo.dev/billing/plans/)
[58](https://www.reddit.com/r/expo/comments/1e2w2ds/is_eas_fully_free_with_heavy_usage/)
[59](https://expo.dev/changelog/2023-08-01-eas-free-plan-limits)
[60](https://www.youtube.com/watch?v=zQKs_KTIR_k)
[61](https://www.youtube.com/watch?v=O9BJBYLmthU)
[62](https://toss.im/tosscert/docs/guides/integration/easy)
[63](https://www.netguru.com/blog/ai-app-development-cost)
[64](https://wtt-solutions.com/blog/ai-app-development-cost-in-2025-key-factors-budget-planning)
[65](https://geekyants.com/blog/ai-app-development-cost-a-complete-guide)
[66](https://thenote.app/note?id=CdXz5zHNQW_CxL9WUB7iM)
[67](https://gist.github.com/ruvnet/e7b9bfa62c62a95aabd15c22710fd624)
[68](https://www.appsrhino.com/blogs/the-top-ai-app-development-platforms)
[69](https://aws.plainenglish.io/the-serverless-architecture-i-designed-for-my-ai-applications-that-costs-under-10-month-b03cff62ac6c)
[70](https://www.youtube.com/watch?v=nR7eePboMZo)
[71](https://www.digitalocean.com/resources/articles/best-ai-app-builder)
[72](https://skywork.ai/blog/openrouter-review-2025/)
[73](https://meku.dev/blog/best-ai-web-app-builders)
[74](https://www.freecodecamp.org/news/serverless-architecture-patterns-and-best-practices/)
[75](https://dev.to/itshayder/breaking-free-ai-api-keys-2025-3-secret-platforms-replacing-paid-services-2708)
[76](https://www.trigyn.com/insights/serverless-architectures-best-practices-and-use-cases)
[77](https://www.openxcell.com/blog/ai-app-development-cost/)
[78](https://aimlapi.com/best-ai-apis-for-free)
[79](https://www.sentinelone.com/cybersecurity-101/cybersecurity/what-is-serverless-architecture/)
[80](https://www.biz4group.com/blog/how-much-does-it-cost-to-develop-ai-app)
[81](https://www.reddit.com/r/AI_Agents/comments/1m1ag00/whats_the_cheapestgood_if_free_but_still_useful/)
[82](https://www.azilen.com/learning/ai-app-development-cost/)
[83](https://www.braintrust.dev/articles/best-llm-evaluation-tools-integrations-2025)
[84](https://www.godofprompt.ai/blog/top-llm-api-providers)
[85](https://the-rogue-marketing.github.io/choosing-best-llm-api-provider-to-build-ai-agents-in-2025/)
[86](https://dev.to/iammtander/design-patterns-for-react-native-applications-a-complete-guide-1pdl)
[87](https://nordicapis.com/the-top-api-architectural-styles-of-2025/)
[88](https://www.claude.com/pricing)
[89](https://reactnative.dev/architecture/overview)
[90](https://futureagi.substack.com/p/top-11-llm-api-providers-in-2025)
[91](https://dev.to/ndrean/liveview-and-pwa-2gn4)
[92](https://northflank.com/blog/vercel-vs-netlify-choosing-the-deployment-platform-in-2025)
[93](https://github.com/pazguille/offline-first)
[94](https://vercel.com/pricing)
[95](https://stackoverflow.com/questions/59031717/difference-in-offline-first-approach-and-pwas)
[96](https://www.reddit.com/r/vercel/comments/1kesodv/how_is_vercel_free_and_is_the_free_tier/)
[97](https://huggingface.co/blog/proflead/firebase-studio)
[98](https://aws.amazon.com/free/ai/)
[99](https://www.youtube.com/watch?v=cK_leoJsBWY)
[100](https://aws.amazon.com/free/)
[101](https://www.reddit.com/r/developersIndia/comments/1lfqc4g/i_built_a_free_ai_chatbot_a_suite_of_dev_tools/)
[102](https://www.reddit.com/r/Firebase/comments/1ho2wz3/is_the_free_version_of_firebase_enough_or_do_i/)
[103](https://www.fullstack.com/labs/resources/blog/use-tensorflow-in-aws-lambda-free-tier)
[104](https://www.linkedin.com/pulse/top-backend-technologies-2025-choosing-right-stack-your-pmikf)
[105](https://blog.logrocket.com/modern-ai-stack-2025/)
[106](https://aws-solutions-library-samples.github.io/ai-ml/guidance-for-multi-provider-generative-ai-gateway-on-aws.html)
[107](https://reflex.dev/blog/2025-05-16-top-5-ai-app-builders/)
[108](https://github.com/aws-solutions-library-samples/guidance-for-multi-provider-generative-ai-gateway-on-aws)
[109](https://cyfuture.ai/blog/best-ai-app-builders-comparison-guide)
[110](https://supabase.com)
[111](https://dev.to/devcommx_c22be1c1553b9816/how-to-build-ai-ready-apps-in-2025-architecture-tools-best-practices-3nb6)
[112](https://www.reddit.com/r/Supabase/comments/1lx1wvx/is_supabase_auth_free_tier_really_this_painful/)
[113](https://docs.litellm.ai/docs/proxy/prod)
[114](https://instance.so/blog/top-10-ai-app-builders-to-try)
[115](https://dev.to/ponikar/ota-updates-in-react-native-1pbo)
[116](https://aloa.co/ai/comparisons/llm-comparison/gemini-vs-deepseek)
[117](https://www.publift.com/blog/app-monetization)
[118](https://revopush.org/revopush-speeds-up-react-native-ota)
[119](https://www.reddit.com/r/apps/comments/1d0gbr9/monetization_strategies_for_ai_apps/)
[120](https://research.aimultiple.com/llm-pricing/)
[121](https://www.binadox.com/blog/modern-digital-area/llm-as-a-service-vs-self-hosted-cost-and-performance-analysis/)
[122](https://www.detectx.com.au/cost-comparison-api-vs-self-hosting-for-open-weight-llms/)
[123](https://tyk.io/learning-center/how-does-a-self-managed-gateway-compare-to-managed-api-gateways/)
[124](https://github.com/invertase/react-native-google-mobile-ads)
[125](https://www.gravitee.io/blog/managed-vs-self-hosted-api-gateway-costs)
[126](https://www.janez.tech/blog/expo-application-services)
[127](https://admob.google.com/home/)
[128](https://www.reddit.com/r/LocalLLaMA/comments/1jzeo0l/the_real_cost_of_hosting_an_llm/)
[129](https://expo.dev/pricing)