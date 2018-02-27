package smoothiet;

public class RaakaAine {

    private Integer id;
    private String nimi;
    private String ohje;
    private String maara;
    private Integer jarjestys;
    private Integer lkm;
    private String smoothie;

    public RaakaAine(Integer id, String nimi) {
        this.id = id;
        this.nimi = nimi;
    }

    public RaakaAine(Integer id, String nimi, String ohje, String maara, Integer jarjestys) {
        this.id = id;
        this.nimi = nimi;
        this.ohje = ohje;
        this.maara = maara;
        this.jarjestys = jarjestys;
    }

    public RaakaAine(Integer id, String nimi, Integer lkm) {
        this.id = id;
        this.nimi = nimi;
        this.lkm = lkm;
    }

    public RaakaAine(Integer id, String nimi, String ohje, String maara, Integer jarjestys, String smoothie) {
        this.id = id;
        this.nimi = nimi;
        this.ohje = ohje;
        this.maara = maara;
        this.jarjestys = jarjestys;
        this.smoothie = smoothie;
    }

    public Integer getId() {
        return this.id;
    }

    public String getNimi() {
        return this.nimi;
    }

    public String getOhje() {
        return this.ohje;
    }

    public String getMaara() {
        return this.maara;
    }

    public Integer getJarjestys() {
        return this.jarjestys;
    }

    public Integer getLkm() {
        return this.lkm;
    }

    public String getSmoothie() {
        return this.smoothie;
    }
}
