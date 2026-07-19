# Americas TechGuard
<img width="389" height="226" alt="image" src="https://github.com/user-attachments/assets/fe2050c8-ac6d-4da8-9e49-ea8fc1ccc505" />

## Sobre o projeto

O Americas TechGuard é uma parceria entre o Florida Institute of Technology
e os Institutos SENAI, financiada pela iniciativa 100,000 Strong in the
Americas (Partners of the Americas, com apoio do Departamento de Estado dos
EUA). A proposta original, submetida em julho de 2024, chamava-se "Americas
Climate Guard: Empowering Precision Disaster Preparedness through Satellite
Integration, AI Prediction, Mobile Alerts, and Inspiring International
Cooperation".

Os três eixos do título estão nas entregas deste índice: integração de dados
satelitais (Semanas 5 e 6), previsão por IA (Período 7) e alertas móveis
(Período 8).

**Monitoramento, previsão e alerta de inundações urbanas no Vale do Itajaí (Blumenau/SC)**

Projeto acadêmico do Centro Universitário SENAI/SC, Campus Florianópolis.
**Rosemeri Borges** · Orientação: Prof. Valério Piana · Prof. Lucas Lacerda · Prof. Alex Salazar

---

Este repositório é o índice do projeto. Cada período tem repositório próprio, com código executável, documentação e evidências.

Blumenau tem 100 enchentes registradas em sua história. Em outubro de 2023 foram quatro em um único mês. O projeto ataca o problema em quatro camadas: onde alaga, quanto alaga, quando alaga, e como o aviso chega em quem está na área de risco.

---

## Os períodos

### 🛰️ Semana 5 · NDVI de Blumenau
*Sensoriamento remoto · Sentinel-2 · Google Earth Engine*

Mapeamento do índice de vegetação por diferença normalizada para o município, como camada de contexto para a resposta hidrológica da bacia. Cobertura vegetal baixa significa escoamento superficial mais rápido.

<!-- TODO: inserir link do repositório da Semana 5 -->

---

### 🗺️ Semana 6 · Suscetibilidade a inundação por HAND
*Modelagem de terreno · WhiteboxTools · DEM*

**[→ Americas-TechGuard-Semana6](https://github.com/RoseBorges44/Americas-TechGuard-Semana6)**

Mapa de suscetibilidade pela metodologia HAND (*Height Above Nearest Drainage*), adaptado do código-base do Prof. Alex Salazar, originalmente desenvolvido para Porto Alegre/RS.

Na área de contribuição hidrográfica de 2.228 km², **16,75 % da área é de ALTA suscetibilidade**, concentrada no eixo central do Itajaí-Açu e ao longo dos ribeirões Velha, Garcia, Itoupava e Fortaleza. O padrão é coerente com o histórico de enchentes do Vale.

**Responde:** onde alaga.

---

### 🧠 Período 7 · Nowcasting espaço-temporal com U-RNN
*Aprendizado profundo · PyTorch · Hidrologia urbana*

**[→ Americas-TechGuard-Semana7](https://github.com/RoseBorges44/Americas-TechGuard-Semana7)**

Reimplementação reduzida do modelo U-RNN (Cao et al., 2025) para previsão da evolução temporal da inundação a partir de chuva, terreno e estados hidrológicos. Arquitetura própria em PyTorch: Skip-ConvGRU, backbone U-like, heads desacopladas, perdas Focal BCE e MSE ponderada.

| Métrica | Valor |
|---|---|
| CSI | 0,678 |
| PR² | 0,685 |
| MAE | 0,010 m |
| RMSE | 0,024 m |
| Inferência | ~0,36 s |

**Responde:** quando e quanto alaga.

---

### 📡 Período 8 · Alerta por LoRa/Meshtastic
*IoT · Sistemas embarcados · JSON · Comunicação off-grid*

**[→ Americas-TechGuard-Semana8](https://github.com/RoseBorges44/Americas-TechGuard-Semana8)**

Cadeia completa de alerta: dados ambientais observados, payload JSON ATG-ENV 1.0, regra de risco ancorada na escada oficial da Defesa Civil de Blumenau, codec compacto, malha Meshtastic, e por fim o celular do morador, via Bluetooth, sem operadora e sem internet.

**Três resultados:**

- **O JSON legível não passa pelo rádio.** Payload canônico de 669 B contra os 233 B que o Meshtastic aceita. Projetei um formato de fio de **23 bytes**, byte-compatível com o firmware ESP32.
- **O mesh não é enfeite.** Mesma física em topologia estrela (tipo LoRaWAN) e em mesh: o nó mais distante passa de **52,7 % para 100 %** de entrega.
- **Validação contra dado oficial.** A cheia de 09/10/2023 foi derivada em 9,93 m contra os 10,19 m registrados pela Defesa Civil, **erro de 0,26 m**, com um mapeamento construído sobre 10.756 dias de climatologia que nunca viu o evento.

**Responde:** como o aviso chega.

---

## Como as camadas se conectam

```
NDVI (Semana 5)  ─┐
HAND (Semana 6)  ─┤
U-RNN (Período 7)─┼─→  ATG-ENV 1.0  ─→  ATG-C1 (23 B)  ─→  Meshtastic  ─→  celular
pluviômetro      ─┤         │
satélite / radar ─┤         └─→  API / banco / dashboard / Defesa Civil
companhia de água─┘
```

O payload **ATG-ENV 1.0**, definido no Período 8, é o contrato que desacopla as camadas. O mesmo envelope serve para um sensor físico, para a saída de um modelo de IA ou para um dado de terceiro. Quem consome não precisa saber a diferença.

Cada camada resolve uma limitação da anterior:

- O **HAND** diz quem alaga a cada cota, e transforma "cota 7,4 m atinge as primeiras vias" em "a sua rua alaga".
- O **U-RNN** prevê a lâmina d'água em ~0,36 s, e transforma o alerta de reativo em antecipatório.
- O **Meshtastic** entrega a mensagem quando energia e telefonia caem, como aconteceu em vários bairros de Blumenau nas cheias de 2023.

---

## Princípios de trabalho

**Dados reais, fontes abertas.** Sentinel-2, ANADEM/SGB-CPRM, ERA5-Land, GloFAS/Copernicus, AlertaBlu. Toda coleta é reproduzível sem chave de API.

**Limiares oficiais, não arbitrários.** A escada de risco vem da Proteção e Defesa Civil de Blumenau (Normalidade, Observação, Atenção, Alerta, Alerta Máximo), não de números escolhidos por conveniência.

**Validação contra dado independente.** Quando existe medida real, ela é confrontada com o resultado, e o erro é publicado, inclusive quando é ruim.

**Limitações declaradas.** Cada entrega tem uma seção dizendo o que ela *não* é. No Período 8, isso inclui o fato de que o pipeline capturou apenas uma das três enchentes registradas na janela analisada, por limitação da resolução temporal do GloFAS.

---

## Contexto

Blumenau enfrentou em outubro de 2023 o mês mais chuvoso de sua história: 453,1 mm, o triplo do esperado, e quatro enchentes. O pico chegou a 10,76 m, e só não foi maior porque a barragem de José Boiteux atingiu capacidade máxima e verteu pela primeira vez desde 1992.

A cheia de 1983, referência histórica da cidade, alcançou 15,34 m. Se ela se repetisse hoje, atingiria ao menos 90 mil pessoas, segundo a Defesa Civil.

É esse o problema que o projeto tenta atacar.

---

*Centro Universitário SENAI/SC, Campus Florianópolis · Americas TechGuard*
