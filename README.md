# Cluster “NanoSim”: Manual do Usuário

Prof. Dr. Alan Barros de Oliveira

Departamento de Física, Universidade Federal de Ouro Preto, Ouro Preto, MG, Brasil. 35400-000.

> Em dezembro de 2026 o cluster foi reinstalado do zero, com novo sistema operacional (Rocky Linux 9),
> sistema de filas (Slurm) e acesso somente por chave SSH. Este manual descreve o funcionamento atual.

## Definições

O computador principal será denominado de `headnode` neste documento, enquanto os secundários serão chamados de `nodes`.
Estes últimos seguem o padrão de nomenclatura `n01, n02, ...`, além do `gosma`. Nos exemplos dados ao longo do texto,
usamos `n##` para denominar um `node` genérico.

## Conexão

O acesso é feito **somente por chave SSH**. Não há senha de acesso.

1. No seu computador, crie um par de chaves (uma única vez). O comando funciona em Linux, macOS e Windows 10/11.

   ```
   ssh-keygen -t ed25519
   ```

   Defina uma *passphrase* quando o programa pedir. Ela protege a sua chave caso o seu computador seja roubado.

2. Envie aos administradores **somente a parte pública** da chave, o arquivo `~/.ssh/id_ed25519.pub` (uma linha).
   **Nunca envie o arquivo sem `.pub`**, que é a sua chave privada.

3. Os administradores vão conferir com você a impressão digital (*fingerprint*) da chave, que você obtém com

   ```
   ssh-keygen -lf ~/.ssh/id_ed25519.pub
   ```

4. Depois de instalada a chave, conecte-se com `ssh -p PORT USERNAME@HOSTIP`.
   Os dados de `PORT`, `USERNAME` e `HOSTIP` são fornecidos diretamente ao usuário.

Para não digitar tudo a cada conexão, crie no seu computador o arquivo `~/.ssh/config` com

```
Host nanosim
    HostName HOSTIP
    Port PORT
    User USERNAME
```

e conecte-se apenas com `ssh nanosim`.

### Transferência de arquivos

Use `scp` ou `rsync` pela mesma conexão SSH. Por exemplo

```
scp -P PORT arquivo.dat USERNAME@HOSTIP:~/pasta/
rsync -av -e "ssh -p PORT" pasta/ USERNAME@HOSTIP:~/pasta/
```

Com o `~/.ssh/config` acima, basta `scp arquivo.dat nanosim:~/pasta/`.

## Visão geral

Os `nodes` estão organizados em filas (*partitions*) do Slurm. O comando `sinfo` mostra o estado de cada fila e de cada `node`.

| Fila | `Nodes` | CPUs por `node` | Memória disponível por `node` |
|---|---|---|---|
| `small` | `n03` a `n07`, `n13` | 8 | 2 GB (`n13`, 6 GB) |
| `medium` (padrão) | `n08` a `n12` | 12 | 13,8 GB |
| `large` | `n01`, `n02` | 16 | 30 GB |
| `gosma` | `gosma` | 64 | 126 GB |

O número de CPUs inclui os *threads* da tecnologia [Intel Hyper-Threading](https://www.intel.com/content/www/us/en/architecture-and-technology/hyper-threading/hyper-threading-technology.html),
isto é, dois por *core* físico.

Nos `nodes` `n01` e `n02` o Slurm usa apenas os 8 *cores* rápidos (16 CPUs com Hyper-Threading). Os 8 *cores* mais
lentos desses processadores não são usados pelo sistema de filas.

O sistema de cada `node` roda inteiramente na memória RAM e ocupa cerca de 1,5 GB dela. Por isso a memória disponível
para os jobs é menor que a memória instalada, sobretudo nos `nodes` de 4 GB da fila `small`.

## Quota em disco

Todos os usuários têm uma quota em disco de `100 GB` no `/home`, que pode ser ultrapassada até `120 GB` por um período
de `7 dias` (*grace period*). O comando `quota -s` mostra o seu uso atual. Pedidos justificados para aumento de quota
podem ser feitos aos administradores do cluster.

## Submissão de jobs

* Os jobs são submetidos ao **sistema de filas Slurm**, a partir do `headnode`.
* **Não execute programas no `headnode`.** Ele serve apenas para editar arquivos, compilar e submeter jobs.
* Não é possível entrar por SSH em um `node` onde você não tenha um job em execução.

Um script de submissão mínimo, salvo por exemplo como `job.sh`

```
#!/bin/bash
#SBATCH --job-name=teste
#SBATCH --partition=medium
#SBATCH --nodes=1
#SBATCH --ntasks=12
#SBATCH --time=2-00:00:00
#SBATCH --output=%x-%j.out

module load gnu15 openmpi5
mpirun ./meu_programa
```

Comandos mais usados

| Comando | Função |
|---|---|
| `sbatch job.sh` | submete o job |
| `squeue -u $USER` | lista os seus jobs |
| `scancel JOBID` | cancela um job |
| `sinfo` | estado das filas e dos `nodes` |
| `srun -p small --pty bash` | sessão interativa em um `node` (para testes curtos) |

O tempo máximo por job é de 7 dias, exceto na fila `gosma`.

## Reserva de `nodes`

Mediante solicitação justificada aos administradores do cluster, qualquer usuário
pode pedir a reserva de `nodes` para si por um período de tempo determinado.
Geralmente o pedido se justifica devido a prazos curtos para finalizações de
artigos, teses, dissertações etc. A reserva é feita no próprio Slurm e os jobs
são submetidos a ela com a opção `--reservation=NOME`.

## Programas

Compiladores e bibliotecas MPI são carregados com o comando `module`. Use `module avail` para ver o que está disponível
e `module load` para carregar.

Cada usuário compila os próprios programas no seu `/home`. Programas compilados no sistema anterior **não** foram
copiados e precisam ser compilados novamente, assim como ambientes conda ou Python (venv), que devem ser recriados.

Programas de uso comum (por exemplo LAMMPS e SIESTA) serão disponibilizados pelos administradores como módulos.
Esta seção será atualizada quando isso acontecer.

## Backups

>
> "Quem tem dois, tem um. Quem tem um, não tem nenhum".
> -- Luiz Cuiuba.
>

Um disco dedicado a backups do `/home` foi instalado. A rotina de backups e a política de retenção estão sendo
configuradas e serão descritas aqui. Até lá, mantenha cópia dos seus dados importantes fora do cluster.
