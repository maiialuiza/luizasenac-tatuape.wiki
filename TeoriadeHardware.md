![Placa-Mãe MSI Pro A620M-E-Aula](https://github.com/user-attachments/assets/f119330a-6d8e-462f-86ca-3c24d85e08c2)

🔹 Identificação dos Componentes da Placa-Mãe

(Amarelo) – Socket do processador (CPU Socket)

(Vermelho) – VRM (Módulo Regulador de Voltagem) e fases de alimentação da CPU

(Verde) – Conector do cooler/fan da CPU (CPU_FAN)

(Roxo claro) – Slots de memória RAM (DIMM DDR4/DDR5 dependendo da placa)

(Azul claro) – Conector de energia da CPU (EPS 8 pinos)

(Vermelho) – Conector auxiliar de ventoinha/chassis fan (CHA_FAN)

(Vermelho) – Conector de energia principal da placa-mãe (ATX 24 pinos)

(Verde) – Conectores SATA (para SSDs e HDs)

(Laranja) – Conectores USB 3.0 internos

(Azul escuro) – Conectores USB 2.0 internos

(Amarelo) – Pinos front panel (Power SW, Reset, HDD LED, Power LED)

(Verde) – Áudio do painel frontal (HD_AUDIO)

(Roxo) – Slot PCIe x1 (placas de expansão menores, como Wi-Fi ou placa de som)

(Roxo claro) – Bateria CMOS (mantém data/hora/BIOS)

(Amarelo) – Slot PCIe x16 (para placa de vídeo)

(Azul claro) – Slot M.2 (para SSD NVMe)

(Marrom) – Conector RGB ou ARGB (para fitas de LED)

(Verde) – Chipset da placa-mãe (controla comunicação entre CPU, RAM e periféricos)

Aula do dia 11/09 - Placa Mãe

🔧 Conectores e Componentes
PWM → conectores da FAN para controle de rotação.

RGB 12V (4 pinos) → iluminação simples.

ARGB 5V (3 pinos) → iluminação endereçável (mais efeitos).

🔊 Speaker e Beeps

Quando existe um speaker na placa-mãe, ele emite sons de diagnóstico (beeps):

Bipes longos e espaçados → problema na memória RAM.

Bipes rápidos sem espaços → problema na placa de vídeo.

🖥️ POST (Power-On Self Test)

É o auto-teste de inicialização realizado pela placa-
mãe.
Identifica se os principais componentes estão funcionando corretamente.

🔌 Conectores Importantes
USB:

Portas azuis (3.0) → mais rápidas.

Portas pretas (2.0) → mais lentas.

SATA → usadas para conectar SSDs e HDDs.

PCIe 1x → usado para placas adicionais como Wi-Fi, capturas de vídeo, etc.

 Material produzido durante as aulas práticas de Hardware e Arquitetura de Computadores.

Capturar

1- CPU 4+4 2-VRM 3- Socket do processador 4- PWM FAN 5- ARGB 6- Debug 7- ATX 
8- USB 3.0 9- USB C 10- CHA FAN 11- SATA 12- Painel frontal 13- USB 2.0 14- Audio 15- NVME SSD 16- Placa de video 17- Pci Express 1x 18- Pci Express 4x 19- Bateria 20-Memoria RAM 21-

<img width="396" height="398" alt="image" src="https://github.com/user-attachments/assets/f5b7bfd4-0a45-4ca0-9963-608ac5b30138" />



1- Socket do processador
 2- VRM 
3-PWM FAN 
4- Memoria
 5- CPU 4+4 
6- Debug 
7-ATX 
8- SATA


# 📚 Resumo de Aulas – Hardware e Tecnologias (Setembro/2025)  

Este repositório reúne minhas **anotações das aulas de hardware**, com foco em **placas-mãe**, **placas de vídeo** e **tecnologias gráficas**.  

---

## 🖥️ Aula – 16/09/2025 | Placas-mãe  

### 🔹 **AMD**
- 🟢 **A** → Linha básica *(modelos de entrada, preço acessível)*  
- 🟡 **B** → Linha intermediária *(bom custo x benefício, mais funções)*  
- 🔴 **X** → Linha avançada *(alto desempenho, recursos completos)*  

### 🔹 **Intel**
- 🟢 **H** → Linha de entrada *(tarefas simples)*  
- 🟡 **B** → Linha intermediária *(equilíbrio entre custo e performance)*  
- 🔴 **Z** → Linha premium *(suporta overclock e funções extras)*  

---

## 🎮 Aula – 19/09/2025 | Placas de Vídeo (GeForce Séries 30, 40 e 50)  

📌 As placas da **NVIDIA GeForce** seguem uma lógica de numeração:  

- 🔹 **Modelos terminados em 50** → Segmento de entrada  
- 🔹 **Modelos terminados em 60** → Segmento intermediário  
- 🔹 **Modelos terminados em 70** → Intermediário avançado *(quase topo de linha)*  

---

## 🚀 Aula – 25/09/2025 | Tecnologias Gráficas e Termos  

### 🔹 **Tecnologias de Renderização**
- 🟩 **NVIDIA** → DLSS *(Deep Learning Super Sampling)*  
- 🟥 **AMD** → FSR *(FidelityFX Super Resolution)*  
- 🟦 **Intel** → Upscan  

### 🔹 **Sufixos das Placas AMD**
- ⚡ **XT** → Extreme  
- 🔥 **XTX** → Extreme Max  

### 🔹 **Outros Termos**
- 🖤 **FE (Founders Edition)** → Versão de referência oficial da **NVIDIA**  
- 💾 **VRAM (Video RAM)** → Memória dedicada a:  
  - 🎮 Jogos  
  - 🤖 Inteligência Artificial  

---

## ✅ Conclusão  
Esses resumos ajudam a **identificar as categorias** de placas-mãe e placas de vídeo, além de apresentar as **principais tecnologias gráficas** utilizadas por **AMD, Intel e NVIDIA**.  

---

## 📊 Tabelas Resumidas  

### 🖥️ Placas-mãe  
| Fabricante | Entrada | Intermediária | Topo de linha |
|------------|---------|---------------|---------------|
| **AMD**    | A       | B             | X             |
| **Intel**  | H       | B             | Z             |

---

### 🎮 Séries de Placas de Vídeo (GeForce 30, 40 e 50)  
| Final do modelo | Categoria                |
|-----------------|--------------------------|
| **50**          | Básica                   |
| **60**          | Intermediária            |
| **70**          | Intermediária / Avançada |

---

### 🚀 Tecnologias de Renderização  
| Fabricante | Tecnologia |
|------------|------------|
| **NVIDIA** | DLSS       |
| **AMD**    | FSR        |
| **Intel**  | Upscan     |

---

### 🔹 Sufixos AMD  
| Sufixo | Significado   |
|--------|---------------|
| **XT** | Extreme       |
| **XTX**| Extreme Max   |

---

### 🔹 Outros Termos  
| Termo | Definição |
|-------|-----------|
| **FE / Founders Edition** | Versão oficial de referência |
| **VRAM** | Usada em jogos e IA |



# 🖥️ Aula do dia 30/09

---

## 🎯 PC FullHD competitivo — até ~ **R$ 6.500**

- **GPU**: MSI NVIDIA GeForce RTX 5060 GDIA GeForce RTX 5060 Gaming OC, 8GB GDDR7  

https://www.kabum.com.br/produto/801934/placa-de-video-msi-rtx-5060-8g-gaming-oc-nvidia-geforce-8gb-gddr7-128bits-dlss-4-opengl-4-6-geforce-rtx-5060-8g-gaming-oc?utm_id=22429436057&gad_source=1&gad_campaignid=22429436057&gbraid=0AAAAADx-HyEQ0aone-VrI7_uf0r70t0Sz&gclid=CjwKCAjwxfjGBhAUEiwAKWPwDjhY0mog4Z1_AlJDYRI5yBRlG5p4QqHkzFSPCZR8ZQMNYkGVqcmLPRoCd9UQAvD_BwE

- [**CPU**: Intel Core i5-14400, 10-core / 16-thread]

https://www.kabum.com.br/produto/524576/processador-intel-core-i5-14400-14-geracao-3-5-ghz-4-7-ghz-turbo-cache-20mb-lga1700-bx8071514400?utm_id=21434223550&gad_source=1&gad_campaignid=21430282493&gbraid=0AAAAADx-HyFiupjhFGhyPuJJ_-HUH4fXa&gclid=CjwKCAjwxfjGBhAUEiwAKWPwDtMEJB_02EYb5fPBVCLCi0Yt2eNrHIh8zZVuB0ztZKevHwS8wPaMpxoCceYQAvD_BwE
  
- **Placa-mãe**: ATX DDR5 intermediária (chipset compatível LGA 1700)  

https://www.kabum.com.br/produto/538406/placa-mae-gigabyte-b760m-gaming-intel-lga-1700-matx-ddr5-chipset-b760-wifi?utm_id=22041504672&gad_source=1&gad_campaignid=22049676843&gbraid=0AAAAADx-HyF-r1dBm80zjpONBNHJlFX73&gclid=CjwKCAjwxfjGBhAUEiwAKWPwDqvO9lmuuWXr9zhjGW-CFOeNIZzfzRurDwyAojC6lKPmKGnNGtRvKhoCnmAQAvD_BwE

- **RAM**: Crucial DDR5 16GB (2×8) 4800MHz 

https://www.kabum.com.br/produto/478116/memoria-ram-crucial-desktop-ddr5-16gb-4800mhz-cl40-1-1v?utm_id=21434223550&gad_source=1&gad_campaignid=21426610959&gbraid=0AAAAADx-HyGjF91IeaqKvsRR3iTQRaCkq&gclid=CjwKCAjwxfjGBhAUEiwAKWPwDnTBz-LDoxfiwbVI_j28te9M24HHBDApd_QDcVFosirlld21JhZ3BRoChwcQAvD_BwE

- **[SSD**: Kingston NV3 1TB NVMe] — ~ **R$ 280-R$ 350** (varia pela loja) 

https://www.kabum.com.br/produto/633107/ssd-kingston-1tb-padrao-nv3-m-2-2280-nvme-4-0-gen-4x4-leitura-6000-e-gravacao-4000mbps-ultra-rapido-snv3s-1000g?utm_id=21434223550&gad_source=1&gad_campaignid=21426610959&gbraid=0AAAAADx-HyGjF91IeaqKvsRR3iTQRaCkq&gclid=CjwKCAjwxfjGBhAUEiwAKWPwDqgsVaJlPf89f-IqAgjvZM5v80t4zpQLU78Esi_IMm49S9WccplixBoC5TgQAvD_BwE

- **Fonte**: ~ 650W, 80 Plus Bronze / Gold

https://www.kabum.com.br/produto/369658/fonte-msi-mag-a650bn-650w-80-plus-bronze-pfc-ativo-com-cabo-preto-306-7zp2b22-ce0?utm_id=21434223550&gad_source=1&gad_campaignid=21426610959&gbraid=0AAAAADx-HyGjF91IeaqKvsRR3iTQRaCkq&gclid=CjwKCAjwxfjGBhAUEiwAKWPwDuLhvnbLGC5Mee6kYQhEcdU6BAvo6NzNTMz7QircWhQUWwv2mt-2NRoC5ZUQAvD_BwE
  
- **Gabinete**: Mid Tower com bom fluxo de ar  

https://www.kabum.com.br/produto/713685/gabinete-kalkan-midgard-mid-tower-lateral-em-vidro-micro-atx-preto-klk00039?utm_id=22446425993&gad_source=1&gad_campaignid=22446425993&gbraid=0AAAAADx-HyGlj6T1XxMYoXzBSO3qV5Mk9&gclid=CjwKCAjwxfjGBhAUEiwAKWPwDgwacXkNkFSWLqcxlFPQY1JPr4uZVky-uNJmcvNxYrFy2qdewZ-QLxoCq5QQAvD_BwE

**⮕ Estimativa total**: dentro dos **R$ 6.500** (dependendo de marcas e frete)

---

## 🖼️ PC para 1440p Jogos, modo história — até ~ **R$ 10.000**

- **GPU**: Gigabyte NVIDIA GeForce RTX 5070 Windforce SFF, 12GB GDDR7  
- **CPU**: Intel Core i9-12900, 16C/24T  
- **Placa-mãe**: mATX/ATX DDR5 compatível com a plataforma LGA 1700  
- **RAM**: 32GB (2×16) DDR5 5600-6000 MHz, baixa latência ideal — ex: Kingston Fury ou similar  
- **SSD**: Adata XPG Gammix S70 Blade 1TB NVMe — rápido para carregar jogos pesados :contentReference[oaicite:2]{index=2}  
- **Fonte**: ~ 750-850W, 80 Plus Gold, modular de preferência  
- **Gabinete**: Mid/Full Tower com boa ventilação e espaço para a GPU  

**⮕ Estimativa total**: próximo de **R$ 9.500-10.000**, dependendo de promoções e frete

---

## 🧰 PC para Trabalho pesado & Edição de vídeo — até ~ **R$ 8.000**

- **GPU**: RTX 4060 8GB ou equivalente que suporte aceleração de vídeo, CUDA/RTX etc  
- **CPU**: AMD Ryzen 7-7700 ou equivalente de alto desempenho em multitarefa  
- **Placa-mãe**: AM5 ou compatível, com boas opções de I/O para armazenamento externo e portas USB rápidas  
- **RAM**: 32GB DDR5 — 6000 MHz ou o mais alto que for estável dentro do orçamento  
- **SSD**: Kingston NV3 1TB NVMe ou um NVMe mais rápido se achar em promoção (~ R$ 280-350) :contentReference[oaicite:3]{index=3}  
- **Fonte**: 750W-850W Gold, para suportar picos)  
- **Gabinete**: Espaçoso, com bom resfriamento, preferível com 2 ventoinhas frontais + exaustor traseiro  

---





 


