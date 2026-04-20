import java.util.ArrayList;
import java.util.Date;

// 1. كلاس السجل البيطري
class DossierMedical {
    private String dateVisite;
    private String diagnostic;

    public DossierMedical(String dateVisite, String diagnostic) {
        this.dateVisite = dateVisite;
        this.diagnostic = diagnostic;
    }

    @Override
    public String toString() {
        return "[" + dateVisite + "] Diagnostic: " + diagnostic;
    }
}

// 2. كلاس الحيوان (Animal)
class Animal {
    private String id;
    private String espece; // أصناف الحيوانات
    private double prixAchat;
    private ArrayList<DossierMedical> examens;

    public Animal(String id, String espece, double prixAchat) {
        this.id = id;
        this.espece = espece;
        this.prixAchat = prixAchat;
        this.examens = new ArrayList<>();
    }

    public void ajouterExamen(String date, String diag) {
        this.examens.add(new DossierMedical(date, diag));
    }

    public String getId() { return id; }
    public String getEspece() { return espece; }

    public void afficherDetails() {
        System.out.println("Animal ID: " + id + " | Espèce: " + espece + " | Prix d'achat: " + prixAchat + " DA");
        for (DossierMedical dm : examens) {
            System.out.println("   - " + dm);
        }
    }
}

// 3. كلاس الموظف (Employé)
class Employe {
    private int idEmploye;
    private String nomComplet;
    private String fonction;

    public Employe(int id, String nom, String fonction) {
        this.idEmploye = id;
        this.nomComplet = nom;
        this.fonction = fonction;
    }

    public void afficherEmploye() {
        System.out.println("ID: " + idEmploye + " | Nom: " + nomComplet + " | Poste: " + fonction);
    }
}

// 4. كلاس إدارة المخزون (Stock d'Aliments)
class StockAliment {
    private String typeAliment;
    private double quantiteKg;

    public StockAliment(String type, double qte) {
        this.typeAliment = type;
        this.quantiteKg = qte;
    }

    public void modifierStock(double qte) {
        this.quantiteKg += qte;
    }

    @Override
    public String toString() {
        return "Type: " + typeAliment + " | Quantité: " + quantiteKg + " kg";
    }
}

// 5. النظام الرئيسي (Système de Gestion de la Ferme)
public class SystemeGestionFerme {
    private ArrayList<Animal> listeAnimaux = new ArrayList<>();
    private ArrayList<Employe> listeEmployes = new ArrayList<>();
    private ArrayList<StockAliment> inventaireAliments = new ArrayList<>();

    // إدارة الموظفين
    public void recruterEmploye(Employe e) {
        listeEmployes.add(e);
    }

    // إدارة الحيوانات
    public void acheterAnimal(Animal a) {
        listeAnimaux.add(a);
        System.out.println("Système: Nouvel animal enregistré (" + a.getEspece() + ")");
    }

    // إدارة المخزون
    public void ajouterStock(StockAliment s) {
        inventaireAliments.add(s);
    }

    // عرض التقرير العام
    public void afficherRapportComplet() {
        System.out.println("\n========== RAPPORT DE LA FERME ==========");
        System.out.println("--- Personnel ---");
        for (Employe e : listeEmployes) e.afficherEmploye();

        System.out.println("\n--- Inventaire des Animaux ---");
        for (Animal a : listeAnimaux) a.afficherDetails();

        System.out.println("\n--- État des Stocks d'Aliments ---");
        for (StockAliment s : inventaireAliments) System.out.println(s);
        System.out.println("=========================================");
    }

    public static void main(String[] args) {
        SystemeGestionFerme farmSystem = new SystemeGestionFerme();

        // 1. إضافة موظفين
        farmSystem.recruterEmploye(new Employe(101, "Ahmed Mansour", "Vétérinaire"));
        farmSystem.recruterEmploye(new Employe(102, "Said Ali", "Ouvrier"));

        // 2. إدارة المخزون
        farmSystem.ajouterStock(new StockAliment("Orge (شعير)", 500.0));
        farmSystem.ajouterStock(new StockAliment("Foin (تبن)", 1200.0));

        // 3. شراء حيوانات وإضافة سجلات طبية
        Animal a1 = new Animal("A001", "Vache Laitière", 250000);
        a1.ajouterExamen("2026-04-15", "Vaccination annuelle complétée");
        farmSystem.acheterAnimal(a1);

        Animal a2 = new Animal("A002", "Mouton Ouled Djellal", 85000);
        farmSystem.acheterAnimal(a2);

        // 4. استظهار النتيجة النهائية
        farmSystem.afficherRapportComplet();

        System.out.println("\nProjet réalisé par: Malak Haga");
    }
}
