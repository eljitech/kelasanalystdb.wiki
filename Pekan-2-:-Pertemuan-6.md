### Pekan 2 : Pertemuan 6
* Schema Diagram in dbdiagram.io <a href="https://dbdiagram.io/d/603900d0fcdcb6230b21ac4d">Lihat disini</a>

<img src="https://github.com/eljitech/kelasanalystdb/blob/master/captures/wiki/1.PNG"/>

* Sourcecode dbdiagram

```.sql
Table tbl_bayar {
  kode_pembayaran VARCHAR(60) PK
  marchant_biller TEXT
}

Table tbl_pembayaransekolah {
  kode_pembayaransekolah VARCHAR(60) PK
  tagihan INT(11)
  qty_jml INT(11)
  no_referensi VARCHAR(60)
}

Table tbl_gerai {
  nomor_gerai VARCHAR(60) PK
  nama_gerai TEXT
  nama_pemilik TEXT
  alamat_gerai TEXT
}

Table tbl_datasiswa {
  NIM VARCHAR(60) PK
  nama_siswa TEXT
}

Table tbl_kasir {
  kode_kasir VARCHAR(60) PK
  nama_kasir TEXT
  shift_kerja TEXT
}

Table tbl_detailbayar {
  kode_detailbayar VARCHAR(60) PK
  tgl_transaksi DATETIME
  kode_pembayaran VARCHAR(60)
  kode_pembayaransekolah VARCHAR(60)
  nomor_gerai VARCHAR(60)
  NIM VARCHAR(60)
  kode_kasir VARCHAR(60)
  deskripsi TEXT
  biaya_admin INT(11)
}

Ref: "tbl_bayar"."kode_pembayaran" < "tbl_detailbayar"."kode_pembayaran"

Ref: "tbl_datasiswa"."NIM" < "tbl_detailbayar"."NIM"

Ref: "tbl_kasir"."kode_kasir" < "tbl_detailbayar"."kode_kasir"

Ref: "tbl_gerai"."nomor_gerai" < "tbl_detailbayar"."nomor_gerai"

Ref: "tbl_pembayaransekolah"."kode_pembayaransekolah" < "tbl_detailbayar"."kode_pembayaransekolah"
```

* ERD (Entity Relationship Diagram) <a href="https://whimsical.com/erd-VA6SEpBnT7YgE8tD4pJ9Vj">Lihat disini</a> akses dengan password : **databaseanalyst**

<img src="https://github.com/eljitech/kelasanalystdb/blob/master/captures/wiki/2.PNG"/>
