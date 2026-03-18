# Resolução de exercícios da matéria de Segurança
### 1. Verificar Status
* **UFW:** `sudo ufw status verbose`
* **iptables:** `sudo iptables -L -n -v`

### 2. Habilitar e Desabilitar
* **UFW:**
    - Habilitar: `sudo ufw enable`
    - Desabilitar: `sudo ufw disable`
* **iptables:**
    - `sudo iptables -F`
    - `sudo iptables -P INPUT ACCEPT`

### 3. Política Padrão Input
* **UFW:** `sudo ufw default deny incoming`
* **iptables:** `sudo iptables -P INPUT DROP`

### 4. Política Padrão Output
* **UFW:** `sudo ufw default allow outgoing`
* **iptables:** `sudo iptables -P OUTPUT ACCEPT`

### 5. Liberar SSH
* **UFW:** `sudo ufw allow 22/tcp`
* **iptables:** `sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT`

### 6. Liberar HTTP
* **UFW:** `sudo ufw allow 80/tcp`
* **iptables:** `sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT`

### 7. Liberar Porta Alta
* **UFW:** `sudo ufw allow 8080/tcp`
* **iptables:** `sudo iptables -A INPUT -p tcp --dport 8080 -j ACCEPT`

### 8. Liberar DNS
* **UFW:** `sudo ufw allow 53/udp`
* **iptables:** `sudo iptables -A INPUT -p udp --dport 53 -j ACCEPT`

### 9. Regras Essenciais
* **Interface Loopback:** `sudo iptables -A INPUT -i lo -j ACCEPT`
* **Conexões Estabelecidas:** `sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT`

### 10. Bloquear Porta 3306
* **UFW:** `sudo ufw deny 3306/tcp`
* **iptables:** `sudo iptables -A INPUT -p tcp --dport 3306 -j DROP`

### 11. Rejeitar Porta 5432
* **UFW:** `sudo ufw reject 5432/tcp`
* **iptables:** `sudo iptables -A INPUT -p tcp --dport 5432 -j REJECT`

### 12. Bloquear um IP específico
* **UFW:** `sudo ufw deny from 1.2.3.4`
* **iptables:** `sudo iptables -A INPUT -s 1.2.3.4 -j DROP`

### 13. Porta para um IP Específico
* **UFW:** `sudo ufw allow from 192.168.1.100 to any port 22 proto tcp`
* **iptables:** `sudo iptables -A INPUT -p tcp -s 192.168.1.100 --dport 22 -j ACCEPT`

### 14. Porta para uma Interface Específica
* **UFW:** `sudo ufw allow in on eth1 to any port 3306`
* **iptables:** `sudo iptables -A INPUT -i eth1 -p tcp --dport 3306 -j ACCEPT`

### 15. Bloquear Pacotes Inválidos
* **iptables:** `sudo iptables -A INPUT -m conntrack --ctstate INVALID -j DROP`

### 16. Listar Regras com Números
* **UFW:** `sudo ufw status numbered`
* **iptables:** `sudo iptables -L INPUT --line-numbers`

### 17. Deletar uma Regra por Número
* **UFW:** `sudo ufw delete 5`
* **iptables:** `sudo iptables -D INPUT 5`

### 18. Resetar Tudo
* **UFW:** `sudo ufw reset`
* **iptables:**
    ```bash
    sudo iptables -P INPUT ACCEPT
    sudo iptables -P FORWARD ACCEPT
    sudo iptables -P OUTPUT ACCEPT
    sudo iptables -t nat -F
    sudo iptables -t mangle -F
    sudo iptables -F
    sudo iptables -X
    ```

### 19. Rate Limiting
* **UFW:** `sudo ufw limit 22/tcp`
* **iptables:**
    ```bash
    sudo iptables -I INPUT -p tcp --dport 22 -m state --state NEW -m recent --set
    sudo iptables -I INPUT -p tcp --dport 22 -m state --state NEW -m recent --update --seconds 60 --hitcount 4 -j DROP
    ```

### 20. Logging
* **UFW:** `sudo ufw log 5432/tcp`
* **iptables:** `sudo iptables -A INPUT -p tcp --dport 5432 -j LOG --log-prefix "FIREWALL_DB: "`

### 21. Redirecionamento de Porta
* **iptables (NAT):**
    ```bash
    sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8080
    ```