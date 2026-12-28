# get_idb_data() 1year

    Code
      head(RcensusPkg::get_idb_data(dataset = "1year", years = c(2023, 2024),
      countries = c("BW", "NO")))
    Output
              GEO_ID     NAME   GENC    POP     YR    AGE    SEX
              <char>   <char> <char> <char> <char> <char> <char>
      1: W140000WOBW Botswana     BW  55728   2023      1      0
      2: W140000WOBW Botswana     BW  28186   2023      1      1
      3: W140000WOBW Botswana     BW  27542   2023      1      2
      4: W140000WOBW Botswana     BW  55957   2023      2      0
      5: W140000WOBW Botswana     BW  28297   2023      2      1
      6: W140000WOBW Botswana     BW  27660   2023      2      2

# get_idb_data() 5year

    Code
      head(RcensusPkg::get_idb_data(dataset = "5year", years = 2023, group = TRUE,
        countries = "US", wide_to_long = TRUE))
    Output
              GEO_ID          NAME  variable     value
              <char>        <char>    <fctr>    <char>
      1: W140000WOUS United States      GENC        US
      2: W140000WOUS United States       POP 336755052
      3: W140000WOUS United States  AREA_KM2   9152064
      4: W140000WOUS United States ASFR15_19      <NA>
      5: W140000WOUS United States ASFR20_24      <NA>
      6: W140000WOUS United States ASFR25_29      <NA>

