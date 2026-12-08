# Type metadata published verbatim

The publish workflow copies the files here to the `vctm` branch without
running them through `mtcvctm publish-vctm`. That tool drops every top-level
member it has no field for, such as the EC TS12 `category` and
`transaction_data_types`.

- `gdc_sca_card_dpc`, `gdc_sca_iban`, `gdc_sca_user`: the SCA types of the
  gdc TS12 demo issuer (`https://sirosid-gdc-siros-issuer.fly.dev`). Each
  extends its WE BUILD base type and adds the TS12 members (CS-12 §7.2). The
  issuer serves each document at its `vct`.
