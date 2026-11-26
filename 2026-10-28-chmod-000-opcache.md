# chmod 000 했는데 PHP 파일이 웹에서 계속 실행됨 → OPcache

- 날짜: 2026-10-28
- 관련 파일: `adm/phpinfo.php` (서버 `/var/www/html/vitamall_stage/adm/phpinfo.php`)

## 문제
MobaXterm SFTP(root)로 `adm/phpinfo.php` 권한을 000으로 바꿨는데도 웹에서 phpinfo가 계속 노출됨.

## 시도한 접근 (막다른 길 포함)
1. SSHFS(E:) 마운트에서 `ls -l` 확인 → 644로 보임. SSHFS 표시/캐시라 서버의 실제 권한과 다를 수 있어 판단 근거로 부적합.
2. 서버에서 `stat -c '%a %U %n'` → `0 apache`. 권한은 실제로 적용돼 있었음.
3. 후보: PHP 실행 계정이 root / 다른 DocumentRoot / OPcache. php-fpm·httpd 재시작 후 접근 차단됨 → OPcache로 확정.

## 최종 해법
`systemctl restart php-fpm`, `systemctl restart httpd` 로 OPcache를 비움.

## 일반화 교훈
- OPcache는 컴파일된 opcode를 공유 메모리에 두고, 재검증할 때 mtime만 본다. chmod는 ctime만 바꾸고 mtime은 그대로라 캐시가 무효화되지 않음 → 파일을 읽지 않고 캐시본을 실행.
- 권한 변경으로 PHP 파일을 막았는데도 열리면: stat로 실제 권한 → PHP 실행 계정 → DocumentRoot → OPcache 순으로 확인. OPcache면 php-fpm 재시작(또는 opcache_reset()).
- SSHFS 마운트에서 보이는 권한은 믿지 말고 서버에서 직접 확인.
- 접근 차단은 권한 변경보다 파일 삭제 또는 웹서버 설정(Require all denied)이 확실함.

## 링크
[[OPcache]], [[PHP-FPM]], [[SSHFS]]
