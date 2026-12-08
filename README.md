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
   No Windows ele fica em `C:\Users\<seu usuário>\.ssh\id_ed25519.pub`.
   **Nunca envie o arquivo sem `.pub`**, que é a sua chave privada.

3. Os administradores vão conferir com você a impressão digital (*fingerprint*) da chave **por um canal diferente**
   daquele usado para enviar o arquivo `.pub` (por ligação ou pessoalmente, por exemplo, se a chave foi enviada pelo
   WhatsApp). Assim se garante que a chave instalada é de fato a sua. Não envie a impressão digital junto com a chave.
   Ela é obtida com

   ```
   ssh-keygen -lf ~/.ssh/id_ed25519.pub
   ```

   No Windows (PowerShell) use

   ```
   ssh-keygen -lf $env:USERPROFILE\.ssh\id_ed25519.pub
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
#SBATCH --ntasks=6
#SBATCH --hint=nomultithread
#SBATCH --time=2-00:00:00
#SBATCH --output=%x-%j.out

module load gnu15 openmpi5
mpirun ./meu_programa
```

A opção `--hint=nomultithread` reserva um *core* físico inteiro para cada processo MPI, que é em geral o mais rápido
para LAMMPS e SIESTA. Nesse caso `--ntasks` vai até o número de *cores* físicos do `node` (metade do número de CPUs da
tabela, por exemplo 6 na fila `medium`). Para usar todos os *threads*, peça `--ntasks` igual ao número de CPUs, sem
`--hint=nomultithread`, e rode com `mpirun --use-hwthread-cpus`. Sem essa opção o `mpirun` recusa iniciar, com a
mensagem *more cpus than are available in your allocation*.

Comandos mais usados

| Comando | Função |
|---|---|
| `sbatch job.sh` | submete o job |
| `squeue -u $USER` | lista os seus jobs |
| `scancel JOBID` | cancela um job |
| `sinfo` | estado das filas e dos `nodes` |
| `srun -p small --pty bash` | sessão interativa em um `node` (para testes curtos) |
| `sacct` | histórico dos seus jobs (tempo, memória usada, estado final) |
| `sshare` | o seu uso recente do cluster, que entra no cálculo da prioridade |

O tempo máximo por job é de 7 dias, exceto na fila `gosma`.

### Memória

Peça a memória do job com `--mem` (por `node`) ou `--mem-per-cpu`. Sem essa opção, o job recebe um valor padrão
por CPU, de 240 MB na fila `small`, 1100 MB na `medium`, 1800 MB na `large` e 1900 MB na `gosma`.
**Um job que ultrapassa a memória pedida é encerrado** pelo sistema, com o estado `OUT_OF_MEMORY` no `sacct`.
Isso protege os `nodes` e permite que vários jobs compartilhem o mesmo `node`.

### Prioridade

A ordem de execução dos jobs segue o critério de *fair share*. Quem usou muito o cluster nos últimos dias tem
prioridade um pouco menor que quem usou pouco, e o tempo de espera na fila também aumenta a prioridade.
Assim nenhum usuário ocupa o cluster sozinho por muito tempo.

## Reserva de `nodes`

Mediante solicitação justificada aos administradores do cluster, qualquer usuário
pode pedir a reserva de `nodes` para si por um período de tempo determinado.
Geralmente o pedido se justifica devido a prazos curtos para finalizações de
artigos, teses, dissertações etc. A reserva é feita no próprio Slurm e os jobs
são submetidos a ela com a opção `--reservation=NOME`.

## Programas

Compiladores, bibliotecas e interpretadores são carregados com o comando `module`. Use `module avail` para ver o que
está disponível e `module load` para carregar. Os mesmos módulos existem no `headnode` e em todos os `nodes`, por isso
carregue nos scripts de submissão os mesmos módulos usados para compilar.

Ao entrar no cluster, os módulos `gnu15` (GCC 15, com `gcc`, `g++` e `gfortran`) e `openmpi5` (OpenMPI 5) já estão
carregados.

| Módulo | Conteúdo |
|---|---|
| `gnu15`, `openmpi5`, `mpich` | compiladores GNU 15 (C, C++, Fortran) e MPI |
| `cmake` | CMake 4 |
| `fftw` | FFTW 3 (com suporte a MPI) |
| `openblas`, `scalapack` | BLAS, LAPACK e ScaLAPACK |
| `netcdf`, `netcdf-fortran`, `hdf5`, `phdf5` | bibliotecas de entrada e saída |
| `gsl`, `metis` | GNU Scientific Library e METIS |
| `python` | Python 3.12 |
| `ruby` | Ruby 3.3 |

Cada usuário compila os próprios programas no seu `/home`. Programas compilados no sistema anterior **não** foram
copiados e precisam ser compilados novamente, assim como ambientes conda ou Python (venv), que devem ser recriados.

### LAMMPS

Receita testada no cluster, a partir do código-fonte do LAMMPS (pasta `lammps-*`)

```
module load gnu15 openmpi5 cmake fftw
mkdir lammps-*/build && cd lammps-*/build
cmake ../cmake -C ../cmake/presets/basic.cmake -D FFT=FFTW3 -D CMAKE_PREFIX_PATH=$FFTW_DIR
make -j 8
```

Pacotes adicionais são ativados com `-D PKG_NOME=on` no comando `cmake`. No script de submissão use
`module load gnu15 openmpi5 fftw` e `mpirun caminho/para/lmp -in entrada.in`.

### SIESTA

Receita testada no cluster, a partir do repositório do SIESTA (pasta `siesta`)

```
module load gnu15 openmpi5 cmake openblas scalapack netcdf netcdf-fortran
cmake -S siesta -B build -DSIESTA_WITH_MPI=ON -DSIESTA_WITH_NETCDF=ON -DSIESTA_WITH_FLOOK=OFF \
      -DBLAS_LIBRARY="-L$OPENBLAS_LIB -lopenblas" -DLAPACK_LIBRARY="-L$OPENBLAS_LIB -lopenblas" \
      -DSCALAPACK_LIBRARY="-L$SCALAPACK_LIB -lscalapack"
cmake --build build -j 8
```

O executável fica em `build/Src/siesta`. No script de submissão carregue os mesmos módulos.

### Python

Use o módulo `python` e crie um ambiente virtual (venv) no seu `/home`. Os pacotes são instalados no `headnode`, que
tem acesso à internet (os `nodes` não têm).

```
module load python
python -m venv ~/venvs/meuenv
source ~/venvs/meuenv/bin/activate
pip install numpy scipy ase
```

No script de submissão use `module load python` e `source ~/venvs/meuenv/bin/activate` antes de chamar o Python.

### Ruby

Use o módulo `ruby`. O comando `gem install` instala as *gems* na pasta `~/.gem` do seu `/home`.

```
module load ruby
gem install NOME
```

## Backups

>
> "Quem tem dois, tem um. Quem tem um, não tem nenhum".
> -- Luiz Cuiuba.
>

Snapshots do `/home` são feitos todas as noites em um disco dedicado a backups.

A política de retenção é a que se segue

* Um snapshot por dia é mantido nos últimos 7 dias.
* Um snapshot por semana é mantido nas últimas 4 semanas.
* Um snapshot por mês é mantido nos últimos 6 meses.
* Nenhum snapshot é mantido por mais de 6 meses.

Os backups não ficam acessíveis diretamente aos usuários. Para recuperar um arquivo apagado ou uma versão anterior,
contacte os administradores do cluster informando o caminho do arquivo e a data aproximada. Pastas `.cache` não entram
nos backups. Mesmo com os backups, mantenha cópia dos seus dados importantes fora do cluster.
