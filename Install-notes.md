Заметки по установке на ALT Linux p11

1. Установить требуемые пакеты

<PRE>
# актуализировать корректные имена пакетов
apt-get install perl-DBI, perl-DBD:Pg, apache2, perl-ExtUtils-MakeMaker-CPANfile, perl-GD, perl-DBI-devel, perl-GD-Text

wget https://cpan.metacpan.org/authors/id/D/DA/DARNOLD/DBD-Chart-0.82.tar.gz
gunzip DBD-Chart-0.82.tar.gz
tar -xvf DBD-Chart-0.82.tar 
cd ./DBD-Chart-0.82
perl ./Makefile.PL
make ; make install
</PRE>

2. Скачать и развернуть КАМАктСоСт

<PRE>
mkdir /var/www/camactsost
mkdir /usr/local/camactsost
cd /usr/local/camactsost
wget https://github.com/bsszerot/camactsost/archive/refs/heads/main.zip ; unzip main.zip
cd camactsost-main
mv cgi html /var/www/camactsost
mv SQL bin conf docs lib ./..
#rm -rf /usr/local/camactsost/camactsost-main
rm -f /var/www/camactsost/cgi/common_parameter.camactsost
ln -s /usr/local/camactsost/conf/common_parameter.camactsost /var/www/camactsost/cgi/common_parameter.camactsost
cd /usr/local/camactsost/conf
# Актуализировать переменные в /var/www/camactsost/cgi/common_parameter.camactsost
# - example - sed -i -e "s/\/home\/cragr\/camactsost/\/usr\/local\/camactsost/g" common_parameter.camactsost
# - example - sed -i -e "s/zrt.ourorbits.com/pg4admin.zerot.local/g" common_parameter.camactsost
ln -s /etc/httpd2/conf/mods-available/cgi.load /etc/httpd2/conf/mods-enabled/cgi.load
</PRE>

3. Настроить Apache. Добавить перед закрывающим тэгом <VirtualHost> в  /etc/httpd2/conf/sites-enabled/000-default.conf

<PRE>
ScriptAlias /camactsost/cgi/ /var/www/camactsost/cgi/
&lt;Directory /var/www/camactsost/cgi/&gt;
     Options ExecCGI FollowSymLinks
     AllowOverride All
     Require all granted
  &lt;/Directory&gt;
Alias /camactsost /var/www/camactsost
&lt;Directory /var/www/camactsost/&gt;
     Options Includes Indexes FollowSymLinks
     AllowOverride All
     Require all granted
  &lt;/Directory&gt;
</PRE>

4. Актуализировать имя домена в файлах каталога /var/www/camactsost/html/include

5. Рестартовать Apache и проверить доступность интерфейса http://<имя_домена_или_IP>/camactosot

6. Установить и сконфигурировать дополнения в кластер СУБД, если востребован соответствующий функционал КАМАктСОСт - pg_wait_sampling, pg_stat_statements, pg_store_plans, pg_cron, ddlx, etc ...

7. развернуть в кластере соотвестсвующие объекты КАМАктСоСт - таблицы, индексы, процедуры, последовательности из  /usr/local/camactsost/SQL/kamactsost_create_tables_v.0.3_20250417_01.sql

8. настроить запуск сбора данных в планировщике операционной системы или иным удобным способом

<PRE>
# -- старт коллектора статистики SAH, повторный пишет, но второй запуск не делает
*/5 * * * * /usr/local/camactsost/bin/start_PG_stats_collector.sh
</PRE>

9. настроить расширенный запуск сбора данных в планировщике СУБД или иным удобным способом

<PRE>
*/2 * * * *  CALL bestat_fill_ws_history()
0 12 * * *   DELETE FROM cron.job_run_details WHERE end_time < now() - interval '7 days'
*/15 * * * * CALL public.bestat_create_snapshot()
</PRE>
