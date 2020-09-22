Os pré-requisitos para instalação do servidor Zabbix são descritos no manual (https://www.zabbix.com/documentation/current/pt/manual/installation/requirements).

\subsection{Pré-requisitos Físicos}
\label{sec:estrutura-zb-hardware}

Segundo a documentação do Zabbix \cite{zb:manual}, para sua instalação são necessárias as seguintes configurações de \emph{Hardware} da máquina:
\begin{itemize}
    \item Memória RAM: Mínimo de 128 MB (pode ser necessário aumentar de acordo com a quantidade de hosts e parâmetros monitorados);
    \item Disco: Mínimo de 256 MB disponíveis (pode ser necessário aumentar de acordo com a quantidade de hosts e parâmetros monitorados);
    \item CPU: Quantidade relativa a quantidade de parâmetros monitorados e da \emph{engine} do SGBD. Em uma configuração mínima (que se aplica a este caso) com uma plataforma CentOS (ou similitar) com menos de 500 \emph{hosts} monitorados é necessário uma CPU de até 2 cores;
    \item Portas usbs para fins diversos.
\end{itemize}
Além disso, embora não citados na documentação são necessárias as seguintes características no que se refere ao \emph{Hardware} da máquina:
\begin{itemize}
    \item Conector fêmea RJ-45: Para conectar o servidor ao \emph{Switch} de rede;
    \item Conector fêmea de vídeo (HDMI, VGA ou outro): Caso queira exibir os gráficos em um segundo monitor, como é de costume para esse tipo de aplicação;
\end{itemize}

\subsection{Pré-requisitos Lógicos}

Os pré-requisitos lógicos iniciais são descritos no momento do \emph{download} do Zabbix, como aparece na \autoref{fig:zab-prereq}:

\begin{figure}[H]
\centering 
\caption{Serviços associados a versão 4.4 do Zabbix} \label{fig:zab-prereq}
\includegraphics[scale=0.4]{imagens/zb-prereq.png}
\legend{Fonte: \cite{zb:prereq}}
\end{figure}

Deste modo, para realizar a instalação do Zabbix 4.4 é necessário:
\begin{itemize}
    \item Sistema Operacional: Ubuntu 18.04 (BIONIC);
    \item Servidor MySQL;
    \item Servidor Apache.
\end{itemize}

Nos pré-requisitos adicionais referenciam também:

\begin{itemize}
    \item Servidor PHP.
\end{itemize}