
Código em Java para o projeto
import java.io.File;
import java.io.FileNotFoundException;
import java.util.ArrayList;
import java.util.Scanner;
class Atleta {
String nome;
int idade;
String modalidade;
double tempo;
public Atleta(String nome, int idade, String modalidade, double tempo) {
this.nome = nome;
this.idade = idade;
this.modalidade = modalidade;
this.tempo = tempo;
}
@Override
public String toString() {
return "Atleta: " + nome + ", Idade: " + idade + ", Modalidade: " + modalidade + ",
Tempo: " + tempo;
}
}
class Main {
public static void main(String[] args) {
ArrayList<Atleta> atletas = new ArrayList<>();
try {
File arquivo = new File("atletas.txt");
Scanner scanner = new Scanner(arquivo);
while (scanner.hasNextLine()) {
String linha = scanner.nextLine();
String[] dados = linha.split(",");
Atleta atleta = new Atleta(dados[0], Integer.parseInt(dados[1]), dados[2],
Double.parseDouble(dados[3]));
atletas.add(atleta);
}
scanner.close();
for (Atleta atleta : atletas) {
System.out.println(atleta);
}
} catch (FileNotFoundException e) {
System.out.println("Arquivo não encontrado: " + e.getMessage());
}
}
}
import java.util.ArrayList;
public class Vetor {
private ArrayList<Atleta> elementos;
public Vetor() {
elementos = new ArrayList<>();
}
public void inserir(Atleta atleta) {
elementos.add(atleta);
}
public void remover(int indice) {
elementos.remove(indice);
}
public void remover(Atleta atleta) {
elementos.remove(atleta);
}
public Atleta buscarPorNome(String nome) {
for (Atleta atleta : elementos) {
if (atleta.nome.equals(nome)) {
return atleta;
}
}
return null;
}
public int tamanho() {
return elementos.size();
}
public Atleta get(int indice) {
return elementos.get(indice);
}
}