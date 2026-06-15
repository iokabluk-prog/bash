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
TEMP_REPORT="/tmp/report_$$.txt"
LOG_FILE="/var/log/log_analysis.log"

# --- ФУНКЦИИ ---
log_message() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" >> "$LOG_FILE"
}

setup_directories() {
    mkdir -p "$STATE_DIR" 2>/dev/null
    chmod 755 "$STATE_DIR"
    touch "$LOG_FILE" 2>/dev/null
    chmod 644 "$LOG_FILE"
}

acquire_lock() {
    exec 200>"$LOCK_FILE"
    if ! flock -n 200; then
        log_message "ERROR: Another instance is running"
        exit 1
    fi
}

release_lock() {
    flock -u 200 2>/dev/null
    rm -f "$LOCK_FILE"
}

# Преобразование даты в формат лога nginx
# Вход: "2024-01-10 12:00:00"
# Выход: "10/Jan/2024:12:00:00"
to_log_format() {
    date -d "$1" '+%d/%b/%Y:%H:%M:%S' 2>/dev/null
}

# Экранирование для sed
escape_for_sed() {
    echo "$1" | sed 's|/|\\/|g; s|\[|\\[|g; s|\]|\\]|g'
}

# Фильтрация логов с помощью sed
filter_by_sed() {
    local log_file="$1"
    local from_time="$2"
    local to_time="$3"
    
    if [ ! -f "$log_file" ]; then
        return 1
    fi
    
    local from_pattern=$(to_log_format "$from_time")
    local to_pattern=$(to_log_format "$to_time")
    
    if [ -z "$from_pattern" ] || [ -z "$to_pattern" ]; then
        cat "$log_file"
        return
    fi
    
    local from_escaped=$(escape_for_sed "$from_pattern")
    local to_escaped=$(escape_for_sed "$to_pattern")
    
    # Используем sed для извлечения диапазона
    sed -n "/$from_escaped/,/$to_escaped/p" "$log_file"
}

# --- ОСНОВНАЯ ЛОГИКА ---

setup_directories
acquire_lock

trap 'release_lock; rm -f "$TEMP_REPORT"' EXIT

# Определяем временной диапазон
if [ -f "$STATE_FILE" ]; then
    FROM_TIME=$(cat "$STATE_FILE")
    TO_TIME=$(date '+%Y-%m-%d %H:%M:%S')
else
    # Первый запуск - берём последний час
    FROM_TIME=$(date -d '1 hour ago' '+%Y-%m-%d %H:%M:%S')
    TO_TIME=$(date '+%Y-%m-%d %H:%M:%S')
fi

log_message "Processing logs from $FROM_TIME to $TO_TIME"

if [ ! -f "$ACCESS_LOG" ]; then
    log_message "ERROR: Access log not found"
    release_lock
    exit 1
fi

# Получаем отфильтрованные логи
FILTERED=$(filter_by_sed "$ACCESS_LOG" "$FROM_TIME" "$TO_TIME")

# Если фильтрация не дала результатов, берём последние 10000 строк
if [ -z "$FILTERED" ]; then
    log_message "No logs in time range, using last 10000 lines"
    FILTERED=$(tail -10000 "$ACCESS_LOG" 2>/dev/null)
fi

# Формируем отчёт
{
    echo "============================================="
    echo "         Hourly Web Server Report"
    echo "============================================="
    echo "Period: $FROM_TIME - $TO_TIME"
    echo "Server: $(hostname)"
    echo "Generated: $(date)"
    echo "Method: sed range filtering"
    echo "============================================="
    echo ""

    if [ -n "$FILTERED" ]; then
        # 1. TOP 10 IP
        echo "--- TOP 10 IP addresses ---"
        echo "$FILTERED" | awk '{print $1}' | sort | uniq -c | sort -rn | head -10 | \
            awk '{print $2 " - " $1 " requests"}'
        echo ""

        # 2. TOP 10 URL
        echo "--- TOP 10 URLs ---"
        echo "$FILTERED" | awk '{print $7}' | sort | uniq -c | sort -rn | head -10 | \
            awk '{print $2 " - " $1 " requests"}'
        echo ""

        # 3. HTTP коды
        echo "--- HTTP Response Codes ---"
        echo "$FILTERED" | awk '{print $9}' | grep -E '^[0-9]{3}$' | sort | uniq -c | sort -rn | \
            awk '{print "HTTP " $2 " : " $1 " requests"}'
        echo ""

        # 4. Статистика
        echo "--- General Statistics ---"
        TOTAL=$(echo "$FILTERED" | wc -l)
        UNIQ=$(echo "$FILTERED" | awk '{print $1}' | sort -u | wc -l)
        ERRORS=$(echo "$FILTERED" | awk '{print $9}' | grep -E '^[45]' | wc -l)
        
        echo "Total requests: $TOTAL"
        echo "Unique IPs: $UNIQ"
        echo "Errors (4xx/5xx): $ERRORS"
        echo ""
    else
        echo "No data available in log file"
        echo ""
    fi

    # 5. Ошибки из error.log
    echo "--- Recent Errors (last 5) ---"
    if [ -f "$ERROR_LOG" ]; then
        tail -50 "$ERROR_LOG" 2>/dev/null | grep -i error | tail -5
    else
        echo "Error log not found"
    fi
    echo ""

    echo "============================================="
    echo "End of report"
} > "$TEMP_REPORT"

# Вывод на экран
cat "$TEMP_REPORT"
echo ""

# Отправка email
if [ -s "$TEMP_REPORT" ]; then
    if command -v msmtp >/dev/null 2>&1; then
        {
            echo "Subject: Hourly report - $(hostname)"
            echo "To: $EMAIL"
            echo "Content-Type: text/plain; charset=utf-8"
            echo ""
            cat "$TEMP_REPORT"
        } | msmtp "$EMAIL" 2>/dev/null
        
        if [ $? -eq 0 ]; then
            log_message "Report sent to $EMAIL"
            echo "✓ Report sent to $EMAIL"
        else
            log_message "Failed to send email"
            echo "✗ Failed to send email"
        fi
    else
        log_message "msmtp not installed"
        echo "✗ msmtp not installed. Install: sudo apt install msmtp"
    fi
fi

# Сохраняем время последнего запуска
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
Period: 2026-06-15 16:51:36 - 2026-06-15 16:53:28
Server: ubuntu01
Generated: Mon Jun 15 04:53:28 PM UTC 2026
Method: sed range filtering
=============================================

--- TOP 10 IP addresses ---
192.168.1.5 - 10 requests
127.0.0.1 - 1 requests
::1 - 1 requests

--- TOP 10 URLs ---
/ - 8 requests
/otus - 3 requests
/favicon.ico - 1 requests

--- HTTP Response Codes ---
HTTP 200 : 5 requests
HTTP 404 : 4 requests
HTTP 304 : 3 requests

--- General Statistics ---
Total requests: 12
Unique IPs: 3
Errors (4xx/5xx): 4

--- Recent Errors (last 5) ---

=============================================
End of report



