Vamos começar implementando a classe Quadra e o método cadastrarQuadra:
`import java.time.LocalDate;

public class Locatario {
    private String nome;
    private String cpf;
    private String telefone;
    private LocalDate dataNascimento;

    public Locatario(String nome, String cpf, String telefone, LocalDate dataNascimento) {
        this.nome = nome;
        this.cpf = cpf;
        this.telefone = telefone;
        this.dataNascimento = dataNascimento;
    }

    public String getNome() {
        return nome;
    }

    public String getCpf() {
        return cpf;
    }

    public String getTelefone() {
        return telefone;
    }

    public LocalDate getDataNascimento() {
        return dataNascimento;
    }

    public void setNome(String nome) {
        this.nome = nome;
    }

    public void setCpf(String cpf) {
        this.cpf = cpf;
    }

    public void setTelefone(String telefone) {
        this.telefone = telefone;
    }

    public void setDataNascimento(LocalDate dataNascimento) {
        this.dataNascimento = dataNascimento;
    }

    public void cadastrarLocatario() {
        String nome = JOptionPane.showInputDialog("Informe o nome do locatário:");
        String cpf = JOptionPane.showInputDialog("Informe o CPF do locatário:");
        String telefone = JOptionPane.showInputDialog("Informe o telefone do locatário:");
        int anoNascimento = Integer.parseInt(JOptionPane.showInputDialog("Informe o ano de nascimento do locatário:"));

        setNome(nome);
        setCpf(cpf);
        setTelefone(telefone);
        setDataNascimento(LocalDate.of(anoNascimento, 1, 1));
    }
}
`
Agora, vamos implementar o método verificarIdade na classe Locatario:

`public boolean verificarIdade() {
    LocalDate hoje = LocalDate.now();
    int idade = hoje.getYear() - dataNascimento.getYear();
    return idade >= 18;
}
`

