/**
 * Classe principal que demonstra o uso da classe Produto.
 * Instancia 3 produtos e imprime o valor total de cada um.
 */
public class Main {

    public static void main(String[] args) {

        // ── Instanciando 3 produtos ──────────────────────────────────────────
        Produto produto1 = new Produto("Notebook",  3500.00, 5);
        Produto produto2 = new Produto("Mouse",       89.90, 20);
        Produto produto3 = new Produto("Teclado",    199.99, 12);

        // ── Imprimindo o valor total de cada produto ─────────────────────────
        System.out.println("=== Relatório de Produtos ===");
        System.out.println();

        imprimirProduto(produto1);
        imprimirProduto(produto2);
        imprimirProduto(produto3);
    }

    /**
     * Método auxiliar para imprimir as informações de um produto.
     *
     * @param p Produto a ser exibido
     */
    private static void imprimirProduto(Produto p) {
        System.out.println("Produto   : " + p.getNome());
        System.out.printf ("Preço     : R$ %.2f%n", p.getPreco());
        System.out.println("Quantidade: " + p.getQuantidade() + " unidades");
        System.out.printf ("Valor total: R$ %.2f%n", p.calcularValorTotal());
        System.out.println("-----------------------------");
    }
}
