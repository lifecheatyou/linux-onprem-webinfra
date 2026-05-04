# Linux On-Premises Web Infrastructure

> 8노드 온프레미스 웹 인프라를 단독 설계·구축한 개인 실습 프로젝트

## 아키텍처
```
DNS(BIND) → HAProxy LB → WEB×3(Apache+PHP, Pacemaker Active-Active HA)
                        → NAS(NFS)  ↗
DB(MySQL) ← SAN(NVMe/TCP) ↗
```

## 구성 노드 (8대)
| 노드 | 역할 | IP |
|---|---|---|
| dns | BIND DNS 서버 | 192.168.56.254 |
| lb | HAProxy 로드밸런서 | 192.168.56.100 |
| wp-web1~3 | Apache+PHP HA 클러스터 | 192.168.57.10~30 |
| nas | NFS 공유 스토리지 | 192.168.58.250 |
| san | NVMe/TCP SAN 스토리지 | 192.168.60.250 |
| db | MySQL 서버 | 192.168.59.100 |

## 기술 스택
| 영역 | 기술 |
|---|---|
| OS | Rocky Linux 9 |
| DNS | BIND (named) |
| Load Balancer | HAProxy |
| HA Cluster | Pacemaker + Corosync (Active-Active) |
| Web/WAS | Apache httpd + PHP + WordPress |
| NAS | NFS Server |
| SAN | NVMe/TCP (nvmetcli) |
| Database | MySQL 8 |
| Storage | LVM (VG/LV) |

## 핵심 구현 내용
- NVMe/TCP SAN 스토리지 구성 — DB 서버에 블록 스토리지 제공
- NFS NAS 공유 스토리지 — WEB 3대가 WordPress 파일 공유
- Pacemaker Active-Active 클러스터 — WEB 3대 동시 서비스
- HAProxy Round-Robin 로드밸런싱

## 미완성 항목 및 개선 방향
| 항목 | 현황 | 개선 방향 |
|---|---|---|
| DB HA | 단일 구성 | MySQL Replication (Active-Standby) |
| LB 이중화 | 단일 구성 | Keepalived VRRP |
| SSL | 미적용 | Let's Encrypt |
| 방화벽 | 기본 설정 | Rich Rule 세분화 |

## 상세 구성 가이드
[docs/리눅스_웹시스템_구성.md](docs/리눅스_웹시스템_구성.md)
