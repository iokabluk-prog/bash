# Предварительно устанавливаем на сервер nginx
 sudo apt install nginx -y
# Создаем тестовый сайт
sudo mkdir -p /var/www/otus
sudo nano /var/www/otus/index.html
html
<!DOCTYPE html>
<html>
<head>
        <meta charset="UTF-8">
        <title>Мой сайт</title>
</head>
<body>
    <h1>Привет, мир!</h1>
    <p>Это  первый сайт на nginx.</p>
</body>
</html>

sudo nano /etc/nginx/sites-available/otus

server {
    listen 80;
    server_name _;  # _ означает любой домен или IP

    root /var/www/otus;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}

  sudo ln -s /etc/nginx/sites-available/otus /etc/nginx/sites-enabled
  sudo nginx -t
  sudo systemctl reload nginx
  # Для отправки отчета по email устанавливаем и настраиваем msmtp
  sudo apt install msmtp msmtp-mta ca-certificates -y
  sudo nano /etc/msmtprc
defaults
auth           on
tls            on
tls_starttls   off
tls_certcheck  off
logfile        /var/log/msmtp.log

account        mailru
host           smtp.mail.ru
port           465
from           i27021985@mail.ru
user           i27021985@mail.ru
password       

account default : mailru

sudo chmod 600 /etc/msmtprc

# Отправляем тестовое сообщение 
echo "Тестовое сообщение" | sudo msmtp iokabluk@gmail.com
# Создаем скрипт
sudo nano /usr/local/bin/log_analyzer.sh
#!/bin/bash

# =====================================================
# Скрипт анализа логов с использованием sed 
# =====================================================

# --- НАСТРОЙКИ ---
ACCESS_LOG="/var/log/nginx/access.log"
ERROR_LOG="/var/log/nginx/error.log"
STATE_DIR="/var/tmp/log_analysis"
STATE_FILE="$STATE_DIR/last_run"
LOCK_FILE="/var/tmp/log_analysis.lock"
EMAIL="iokabluk@gmail.com"
EMAIL_SUBJECT="Hourly web server report - $(date '+%Y-%m-%d %H:%M')"
TEMP_REPORT="/tmp/report_$$.txt"
LOG_FILE="/var/log/log_analysis.log"

# --- ФУНКЦИИ ---
log_message() {
    local msg="[$(date '+%Y-%m-%d %H:%M:%S')] $1"
    echo "$msg" >> "$LOG_FILE"
}

setup_directories() {
    if [ ! -d "$STATE_DIR" ]; then
        mkdir -p "$STATE_DIR" 2>/dev/null
        chmod 755 "$STATE_DIR"
    fi
    
    if [ ! -f "$LOG_FILE" ]; then
        touch "$LOG_FILE" 2>/dev/null
        chmod 644 "$LOG_FILE"
    fi
}

acquire_lock() {
    if [ -f "$LOCK_FILE" ]; then
        local old_pid
        old_pid=$(cat "$LOCK_FILE" 2>/dev/null)
        if kill -0 "$old_pid" 2>/dev/null; then
            log_message "ERROR: Another instance (PID: $old_pid) is running"
            return 1
        else
            rm -f "$LOCK_FILE"
        fi
    fi
    echo $$ > "$LOCK_FILE"
    return 0
}

release_lock() {
    rm -f "$LOCK_FILE"
}

# Преобразование даты в формат лога nginx
date_to_log_format() {
    date -d "$1" '+%d/%b/%Y:%H:%M:%S' 2>/dev/null
}

# Экранирование для sed
escape_sed() {
    echo "$1" | sed 's/\//\\\//g' | sed 's/\[/\\[/g' | sed 's/\]/\\]/g'
}

# Фильтрация логов через sed
filter_logs() {
    local log_file="$1"
    local from_time="$2"
    local to_time="$3"
    
    if [ ! -f "$log_file" ]; then
        return 1
    fi
    
    local from_pattern
    local to_pattern
    
    from_pattern=$(date_to_log_format "$from_time")
    to_pattern=$(date_to_log_format "$to_time")
    
    if [ -z "$from_pattern" ] || [ -z "$to_pattern" ]; then
        return 1
    fi
    
    from_pattern=$(escape_sed "$from_pattern")
    to_pattern=$(escape_sed "$to_pattern")
    
    sed -n "/$from_pattern/,/$to_pattern/p" "$log_file"
}

# --- ОСНОВНАЯ ЛОГИКА ---

setup_directories

if ! acquire_lock; then
    exit 1
fi

trap 'release_lock; rm -f "$TEMP_REPORT"' EXIT

# Определение временного диапазона
if [ -f "$STATE_FILE" ]; then
    FROM_TIME=$(cat "$STATE_FILE")
    TO_TIME=$(date '+%Y-%m-%d %H:%M:%S')
else
    FROM_TIME=$(date -d '1 hour ago' '+%Y-%m-%d %H:%M:%S')
    TO_TIME=$(date '+%Y-%m-%d %H:%M:%S')
fi

log_message "Processing logs from $FROM_TIME to $TO_TIME"

if [ ! -f "$ACCESS_LOG" ]; then
    log_message "ERROR: Access log not found: $ACCESS_LOG"
    release_lock
    exit 1
fi

log_message "Filtering logs with sed"

# Получаем отфильтрованные логи
FILTERED_LOGS=$(filter_logs "$ACCESS_LOG" "$FROM_TIME" "$TO_TIME")

if [ -z "$FILTERED_LOGS" ]; then
    log_message "WARNING: No logs found in time range"
    FILTERED_LOGS=""
fi

# Формирование отчёта
{
    echo "============================================="
    echo "         Hourly Web Server Report"
    echo "============================================="
    echo "Period: $FROM_TIME - $TO_TIME"
    echo "Server: $(hostname)"
    echo "Generated: $(date)"
    echo "============================================="
    echo ""

    # 1. TOP 10 IP адресов
    echo "--- TOP 10 IP addresses ---"
    if [ -n "$FILTERED_LOGS" ]; then
        echo "$FILTERED_LOGS" | awk '{print $1}' | sort | uniq -c | sort -rn | head -10 | while read count ip; do
            echo "$ip - $count requests"
        done
    else
        echo "No data available"
    fi
    echo ""

    # 2. TOP 10 URL
    echo "--- TOP 10 URLs ---"
    if [ -n "$FILTERED_LOGS" ]; then
        echo "$FILTERED_LOGS" | awk '{print $7}' | sort | uniq -c | sort -rn | head -10 | while read count url; do
            echo "$url - $count requests"
        done
    else
        echo "No data available"
    fi
    echo ""

    # 3. HTTP коды ответов
    echo "--- HTTP Response Codes ---"
    if [ -n "$FILTERED_LOGS" ]; then
        echo "$FILTERED_LOGS" | awk '{print $9}' | awk '/^[0-9]{3}$/' | sort | uniq -c | sort -rn | while read count code; do
            echo "HTTP $code : $count requests"
        done
    else
        echo "No data available"
    fi
    echo ""

    # 4. Общая статистика
    echo "--- General Statistics ---"
    if [ -n "$FILTERED_LOGS" ]; then
        TOTAL=$(echo "$FILTERED_LOGS" | wc -l)
        UNIQ_IP=$(echo "$FILTERED_LOGS" | awk '{print $1}' | sort -u | wc -l)
        SUCCESS=$(echo "$FILTERED_LOGS" | awk '{print $9}' | awk '$1 ~ /^2/ {c++} END {print c+0}')
        REDIRECTS=$(echo "$FILTERED_LOGS" | awk '{print $9}' | awk '$1 ~ /^3/ {c++} END {print c+0}')
        CLIENT_ERR=$(echo "$FILTERED_LOGS" | awk '{print $9}' | awk '$1 ~ /^4/ {c++} END {print c+0}')
        SERVER_ERR=$(echo "$FILTERED_LOGS" | awk '{print $9}' | awk '$1 ~ /^5/ {c++} END {print c+0}')
        
        echo "Total requests: $TOTAL"
        echo "Unique IP addresses: $UNIQ_IP"
        echo "Successful (2xx): $SUCCESS"
        echo "Redirects (3xx): $REDIRECTS"
        echo "Client errors (4xx): $CLIENT_ERR"
        echo "Server errors (5xx): $SERVER_ERR"
    else
        echo "No data available"
    fi
    echo ""

    # 5. Ошибки из error.log
    echo "--- Recent Errors (last 10) ---"
    if [ -f "$ERROR_LOG" ]; then
        tail -100 "$ERROR_LOG" 2>/dev/null | awk '/\[error\]/ {print}' | tail -10
    else
        echo "Error log not found: $ERROR_LOG"
    fi
    echo ""

    echo "============================================="
    echo "End of report"
} > "$TEMP_REPORT"

# Отправка email
if [ -s "$TEMP_REPORT" ]; then
    if command -v msmtp >/dev/null 2>&1; then
        (
            echo "Subject: $EMAIL_SUBJECT"
            echo "To: $EMAIL"
            echo "Content-Type: text/plain; charset=utf-8"
            echo ""
            cat "$TEMP_REPORT"
        ) | msmtp "$EMAIL" 2>/dev/null
        
        if [ $? -eq 0 ]; then
            log_message "Report sent to $EMAIL"
            echo "Report sent to $EMAIL"
        else
            log_message "ERROR: Failed to send email"
            echo "Failed to send email"
        fi
    else
        log_message "ERROR: msmtp not found"
        echo "msmtp not found. Report saved to $TEMP_REPORT"
        cat "$TEMP_REPORT"
    fi
else
    log_message "ERROR: Report file is empty"
fi

# Сохраняем время
echo "$TO_TIME" > "$STATE_FILE"

log_message "Analysis completed"
release_lock
exit 0
# Делаем файл исполняемым
sudo chmod +x /usr/local/bin/log_analyzer.sh
# Выполняем тестовый запуск скрипта
sudo /usr/local/bin/log_analyzer.sh
Report sent to iokabluk@gmail.com
# Настраиваем CRON 
sudo crontab -e
# Добавляем для запуска раз в 60 минут
*/60 * * * * /usr/local/bin/log_analyzer.sh
# Результат на почту отправляется отчет
=============================================
         Hourly Web Server Report
=============================================
Period: 2026-06-15 16:35:01 - 2026-06-15 16:40:01
Server: ubuntu01
Generated: Mon Jun 15 04:40:01 PM UTC 2026
=============================================

--- TOP 10 IP addresses ---
No data available

--- TOP 10 URLs ---
No data available

--- HTTP Response Codes ---
No data available

--- General Statistics ---
No data available

--- Recent Errors (last 10) ---

=============================================
End of report



