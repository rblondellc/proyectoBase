package cl.evaluacion.qa.pages;



import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.testng.Assert;

import com.relevantcodes.extentreports.ExtentTest;

import cl.evaluacion.qa.helpers.Helper;
import cl.evaluacion.qa.helpers.PageWeb;

public class LoginPage extends PageWeb {

	//Inicio sesion
	private By username;
	private By clave;
	private By validarIngreso;
	private By imputLogin;
	private By ingresoOK;

		
	// Constructor
	public LoginPage(WebDriver driver, ExtentTest test, Boolean TAKE_SS, int seconds) {
		super(driver, test, TAKE_SS, seconds);

		
		this.validarIngreso = By.xpath("//*[@id=\"flash\"]");// By.className("flash error");  By.xpath("//*[@id=\"content\"]/div/h2");   
		
		//Localizadores formulario login
		this.username = By.id("username");
		this.clave = By.id("password");
		this.imputLogin = By.xpath("//*[@id=\"login\"]/button");
		this.ingresoOK = By.xpath("//*[@id=\"content\"]/div/h4"); //  By.className("flash success");
		
	}
	
    
    public void inicioSesion(String subDir) {
    	Helper.waitSeconds(2);
		Helper.addEvidence(TAKE_SS, driver, test, "Formulario sin datos", subDir, "Inicio sin datos");
		driver.findElement(username).sendKeys("rblondell");
		driver.findElement(clave).sendKeys("123456");
		Helper.addEvidence(TAKE_SS, driver, test, "Formulario con datos", subDir, "Inicio con datos");
		driver.findElement(imputLogin).click();
		Helper.waitSeconds(3);
		Helper.addEvidence(TAKE_SS, driver, test, "Mensaje de validacion", subDir, "Your username is invalid!");
    }
    
    public void inicioSesionvalido(String subDir) {
    	Helper.waitSeconds(2);
		Helper.addEvidence(TAKE_SS, driver, test, "Formulario sin datos casoOk", subDir, "Inicio sin datosCaso OK");
		driver.findElement(username).sendKeys("tomsmith");
		driver.findElement(clave).sendKeys("SuperSecretPassword!");
		Helper.addEvidence(TAKE_SS, driver, test, "Formulario con datos validos", subDir, "Inicio con datos validos");
		driver.findElement(imputLogin).click();
		Helper.waitSeconds(3);
		Helper.addEvidence(TAKE_SS, driver, test, "Mensaje de validacion ok", subDir, "You logged into a secure area!");
    }
	
	public void assertIngreso(String titulo) {
		Assert.assertEquals(driver.findElement(validarIngreso).getText(), titulo);

	}
	
	public void assertIngresook(String titulo) {
		Assert.assertEquals(driver.findElement(ingresoOK).getText(), titulo);

	}
}
