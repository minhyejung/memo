# Memo

## Nginx 권한 설정 (sudo 없이 reload)

### sudoers 파일 생성
```bash
sudo visudo -f /etc/sudoers.d/nginx-reload
```

### 추가할 내용
```
nginx ALL=(root) NOPASSWD: /usr/bin/systemctl reload nginx, /usr/bin/systemctl reload nginx.service, /usr/sbin/nginx -t
```

### 사용 명령어
```bash
sudo nginx -t                      # 설정 테스트
sudo systemctl reload nginx        # nginx 재시작
```
