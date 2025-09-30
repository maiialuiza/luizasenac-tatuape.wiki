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


**AULA DO DIA 30/09**

PC completo FullHD competitivo até $6.500,00

Placa de Vídeo MSI NVIDIA GeForce RTX 5060 Gaming OC, 8GB, GDDR7, DLSS, Ray Tracing, 912-V537-023, R$ 2.359,99

https://www.terabyteshop.com.br/produto/36814/placa-de-video-msi-nvidia-geforce-rtx-5060-gaming-oc-8gb-gddr7-dlss-ray-tracing-912-v537-023

Processador Intel Core i5 14400, 3.5 GHz (4.7GHz Turbo), 14ª Geração, 10-Cores 16-Threads, LGA 1700, BX8071514400, R$ 1.149,90

https://www.terabyteshop.com.br/produto/27611/processador-intel-core-i5-14400-35-ghz-47ghz-turbo-14-geracao-10-cores-16-threads-lga-1700-bx8071514400

Placa Mãe Colorful iGame Z790D5 Loong Edition V20, Chipset Z790, Intel LGA 1700, ATX, DDR5, Branco, R$ 2.819,99 

https://www.terabyteshop.com.br/produto/31213/placa-mae-colorful-igame-z790d5-loong-edition-v20-chipset-z790-intel-lga-1700-atx-ddr5-branco

**TOTAL** R$ 6.329,88

**PC completo para 1440p Jogos modo história até R$10.000,00**

Placa de Vídeo Gigabyte NVIDIA GeForce RTX 5070 Windforce SFF, 12GB, GDDR7, DLSS, Ray Tracing, GV-N5070WF3-12GD, R$ 4.099,00 

https://www.terabyteshop.com.br/produto/35380/placa-de-video-gigabyte-nvidia-geforce-rtx-5070-windforce-sff-12gb-gddr7-dlss-ray-tracing-gv-n5070wf3-12gd?gad_source=1&gad_campaignid=22863459972&gbraid=0AAAAADm8AXR0HvYRysDjPgH8_imK296E3&gclid=CjwKCAjw_-3GBhAYEiwAjh9fUIdMtsvGCDLqET3hQcBYwgpl02bLRCxITlkjyeLrPrdyv9EiJycq3xoCVp0QAvD_BwE

Processador Intel Core i9 12900, 2.4GHz (5.1GHz Turbo), 12ª Geração, 16-Cores 24-Threads, LGA 1700, BX8071512900, R$ 2.099,00

https://www.terabyteshop.com.br/produto/20116/processador-intel-core-i9-12900-24ghz-51ghz-turbo-12-geracao-16-cores-24-threads-lga-1700?srsltid=AfmBOooJo8KiWiMjBuR4TbyVdsFV-3X9e6ph6sKpQwcJpBkOPwDcevnN 

Placa Mãe Asus Prime H610M-A, Chipset H610, Intel LGA 1700, mATX, DDR5, 90MB1G20-M0EAY0, R$ 699,90

https://www.terabyteshop.com.br/produto/29055/placa-mae-asus-prime-h610m-a-chipset-h610-intel-lga-1700-matx-ddr5-90mb1g20-m0eay0 

**TOTAL** R$ 6.897,90


**PC completo para trabalho pesado e edição de vídeo de R$8.000,00**

Placa De Vídeo RTX 4060 8GB Gddr6 128 Bits Xlr8 Dual Fan Verto Pny, R$ 3.063,98 

https://www.kabum.com.br/produto/708642/placa-de-video-rtx-4060-8gb-gddr6-128-bits-xlr8-dual-fan-verto-pny?utm_id=21434223550&gad_source=1&gad_campaignid=21430282493&gbraid=0AAAAADx-HyEaT9Ag9vGhbwKRVl8vKqZ7-&gclid=CjwKCAjw_-3GBhAYEiwAjh9fUIEhWq-hXl2lFfGCOJFWoLrNUHfCDvjK3PIlvVL-m1TeKaGW-tOLyxoCJMIQAvD_BwE

Processador AMD Ryzen 7 7700, 5.3GHz Max Turbo, Cache 40MB, AM5, 8 Núcleos, Vídeo Integrado - 100-100000592BOX, R$ 1.769,00

https://www.kabum.com.br/produto/405801/processador-amd-ryzen-7-7700-5-3ghz-max-turbo-cache-40mb-am5-8-nucleos-video-integrado-100-100000592box?utm_id=22429436063&gad_source=1&gad_campaignid=22429436063&gbraid=0AAAAADx-HyHLxuqEMcGPZ4VC0DBd2Jgx4&gclid=CjwKCAjw_-3GBhAYEiwAjh9fUBSBpTQ0qo_uPyda9reFCbRLv4VElktccb4jVzqJNVyJ33-jrWw36BoCWzQQAvD_BwE

Placa Mae Gigabyte B650M H, DDR5, Socket AMD AM5, M-ATX, Chipset AMD B650, B650M-H, R$ 799,99

https://www.pichau.com.br/placa-mae-gigabyte-b650m-h-ddr5-socket-amd-am5-m-atx-chipset-amd-b650-b650m-h?gad_source=1&gad_campaignid=17426025554&gbraid=0AAAAADvAK90e4kElKWa5iSKjxUbXkja3D&gclid=CjwKCAjw_-3GBhAYEiwAjh9fUO5_P_dvYC5Ji2y795wr9QRbZ0Q8BPxK7LsRfAzbVAi5sL11VDriwRoCUqcQAvD_BwE




 


