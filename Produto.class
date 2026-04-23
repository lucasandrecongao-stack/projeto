/**
 * Classe que representa um Produto em um sistema de loja simples.
 * Demonstra os conceitos de encapsulamento (atributos privados + getters/setters).
 */
public class Produto {

    // ── Atributos privados (encapsulamento) ──────────────────────────────────
    private String nome;
    private double preco;
    private int    quantidade;

    // ── Construtor completo ──────────────────────────────────────────────────
    /**
     * Cria um novo Produto com todos os atributos definidos.
     *
     * @param nome       Nome do produto
     * @param preco      Preço unitário do produto
     * @param quantidade Quantidade em estoque
     */
    public Produto(String nome, double preco, int quantidade) {
        this.nome       = nome;
        this.preco      = preco;
        this.quantidade = quantidade;
    }

    // ── Getters ──────────────────────────────────────────────────────────────
    public String getNome() {
        return nome;
    }

    public double getPreco() {
        return preco;
    }

    public int getQuantidade() {
        return quantidade;
    }

    // ── Setters ──────────────────────────────────────────────────────────────
    public void setNome(String nome) {
        this.nome = nome;
    }

    public void setPreco(double preco) {
        this.preco = preco;
    }

    public void setQuantidade(int quantidade) {
        this.quantidade = quantidade;
    }

    // ── Método de negócio ────────────────────────────────────────────────────
    /**
     * Calcula o valor total do produto em estoque.
     *
     * @return preco * quantidade
     */
    public double calcularValorTotal() {
        return preco * quantidade;
    }
}
