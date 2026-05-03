# Atividade: Controle de Níveis de Água
# Aluno: Diogo Henrique
# Disciplina: Desenvolvimento de Sistemas I

from colorama import Fore, Style, init

# Inicializa o colorama (necessário para alguns terminais)
init()

def exibir_status_reservatorio(nivel):
    """
    Função que define a cor e a mensagem com base no nível informado.
    """
    # Lista com as situações e cores correspondentes
    # Seguindo a tabela: Nível 1 (Vermelho) até Nível 5 (Azul)
    niveis_config = [
        {"situacao": "Muito baixo (crítico)", "cor": Fore.RED},    # Nível 1
        {"situacao": "Baixo", "cor": Fore.YELLOW},               # Nível 2
        {"situacao": "Médio", "cor": Fore.GREEN},                # Nível 3
        {"situacao": "Alto", "cor": Fore.CYAN},                  # Nível 4
        {"situacao": "Muito alto (alerta)", "cor": Fore.BLUE}     # Nível 5
    ]
    
    # Ajusta o índice (nível 1 é índice 0 na lista)
    indice = nivel - 1
    
    if 0 <= indice < len(niveis_config):
        config = niveis_config[indice]
        print(f"Nível {nivel}: {config['cor']}{config['situacao']}{Style.RESET_ALL}")
    else:
        print("Nível inválido!")

# Simulação do sistema de monitoramento
print("-" * 40)
print("SISTEMA DE MONITORAMENTO DE RESERVATÓRIO")
print("-" * 40)

# Lista de níveis para simular a leitura do sensor
leituras_sensor = [1, 2, 3, 4, 5]

# Percorre a lista de leituras e chama a função para exibir
for leitura in leituras_sensor:
    exibir_status_reservatorio(leitura)

# Garante que o terminal volte ao normal no final
print(Style.RESET_ALL)
print("-" * 40)
print("Simulação finalizada.")
