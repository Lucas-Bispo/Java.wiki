Vamos começar implementando a classe Quadra e o método cadastrarQuadra:

`
public class Quadra {
    private String nome;
    private String tipo;
    private double valorMinuto;

    public Quadra(String nome, String tipo, double valorMinuto) {
        this.nome = nome;
        this.tipo = tipo;
        this.valorMinuto = valorMinuto;
    }

    public String getNome() {
        return nome;
    }

    public String getTipo() {
        return tipo;
    }

    public double getValorMinuto() {
        return valorMinuto;
    }

    public void setNome(String nome) {
        this.nome = nome;
    }

    public void setTipo(String tipo) {
        this.tipo = tipo;
    }

    public void setValorMinuto(double valorMinuto) {
        this.valorMinuto = valorMinuto;
    }

    public void cadastrarQuadra() {
        String nome = JOptionPane.showInputDialog("Informe o nome da quadra:");
        String tipo = JOptionPane.showInputDialog("Informe o tipo da quadra:");
        double valorMinuto = Double.parseDouble(JOptionPane.showInputDialog("Informe o valor do minuto:"));

        setNome(nome);
        setTipo(tipo);
        setValorMinuto(valorMinuto);
    }
}

`