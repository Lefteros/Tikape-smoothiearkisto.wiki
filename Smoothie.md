package smoothiet;

public class Smoothie {

    private Integer id;
    private String nimi;

    public Smoothie(Integer id, String nimi) {
        this.id = id;
        this.nimi = nimi;
    }

    public Integer getId() {
        return this.id;
    }

    public String getNimi() {
        return this.nimi;
    }

}
