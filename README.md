# GTSRB — Reconhecimento de Sinais de Trânsito

Projeto de Visão por Computador e Processamento de Imagem | Universidade do Minho | 2025/2026

**Grupo:**
- Carolina Cruz (PG59753)
- Francisco Lopes (PG60255)
- Jaime Silva (PG61529)

## Estrutura
- `Fase1_VCPI.ipynb` — notebook com todos os modelos e experiências
- `Projeto_vcpi.pdf` — relatório do projeto

## Como correr
1. Instalar dependências: `pip install torch torchvision torchinfo scikit-learn`
2. Colocar o dataset nas pastas `train_images/` e `test_images/`
3. Correr o notebook célula a célula

## Dataset
GTSRB (German Traffic Sign Recognition Benchmark)
Download automático via `torchvision.datasets.GTSRB`

## Resultados
| Modelo | Augmentation | Test Accuracy |
|--------|-------------|---------------|
| Conv_II | Sem augmentation | ~98% |
| Conv_II | Geométrico | ~98% |
| Conv_II | Fotométrico | ~99% |
| Conv_II | Combinado | ~99% |
| ResNet18 (TL) | Sem augmentation | ~96% |
| ResNet18 (TL) | Combinado | ~83% |
| VGG16 (TL) | Combinado | ~99% |
