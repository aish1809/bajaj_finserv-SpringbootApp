import React, { useState } from 'react';
import { CheckCircle, Code, Database, Send, FileCode, AlertCircle } from 'lucide-react';

export default function BajajFinservGuide() {
  const [activeTab, setActiveTab] = useState('overview');

  const tabs = [
    { id: 'overview', label: 'Overview', icon: AlertCircle },
    { id: 'pom', label: 'pom.xml', icon: FileCode },
    { id: 'properties', label: 'Properties', icon: FileCode },
    { id: 'main', label: 'Main App', icon: Code },
    { id: 'service', label: 'Service', icon: Send },
    { id: 'models', label: 'Models', icon: Database },
    { id: 'build', label: 'Build & Submit', icon: CheckCircle }
  ];

  const TabButton = ({ tab }) => {
    const Icon = tab.icon;
    return (
      <button
        onClick={() => setActiveTab(tab.id)}
        className={`flex items-center gap-2 px-4 py-2 rounded-lg transition-all ${
          activeTab === tab.id
            ? 'bg-blue-600 text-white shadow-lg'
            : 'bg-gray-100 text-gray-700 hover:bg-gray-200'
        }`}
      >
        <Icon size={18} />
        <span className="font-medium">{tab.label}</span>
      </button>
    );
  };

  return (
    <div className="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100 p-6">
      <div className="max-w-6xl mx-auto">
        <div className="bg-white rounded-2xl shadow-2xl overflow-hidden">
          <div className="bg-gradient-to-r from-blue-600 to-indigo-600 p-8 text-white">
            <h1 className="text-3xl font-bold mb-2">Bajaj Finserv Health Qualifier</h1>
            <p className="text-blue-100">Spring Boot Webhook Challenge - Complete Implementation Guide</p>
          </div>

          <div className="p-6">
            <div className="flex flex-wrap gap-2 mb-6">
              {tabs.map(tab => <TabButton key={tab.id} tab={tab} />)}
            </div>

            <div className="bg-gray-50 rounded-xl p-6">
              {activeTab === 'overview' && (
                <div className="space-y-4">
                  <h2 className="text-2xl font-bold text-gray-800 mb-4">Project Overview</h2>
                  
                  <div className="bg-blue-50 border-l-4 border-blue-600 p-4 rounded">
                    <h3 className="font-bold text-blue-900 mb-2">Task Summary</h3>
                    <ul className="space-y-2 text-gray-700">
                      <li>✓ Create Spring Boot app that runs on startup</li>
                      <li>✓ Generate webhook by sending POST request</li>
                      <li>✓ Solve SQL problem based on your registration number</li>
                      <li>✓ Submit solution to webhook URL with JWT token</li>
                    </ul>
                  </div>

                  <div className="bg-yellow-50 border-l-4 border-yellow-600 p-4 rounded">
                    <h3 className="font-bold text-yellow-900 mb-2">Important Notes</h3>
                    <ul className="space-y-2 text-gray-700">
                      <li>⚠️ Last 2 digits of regNo determine your question (Odd=Q1, Even=Q2)</li>
                      <li>⚠️ Replace placeholder values with YOUR details</li>
                      <li>⚠️ No controllers needed - everything runs on startup</li>
                      <li>⚠️ Use JWT token in Authorization header for submission</li>
                    </ul>
                  </div>

                  <div className="bg-green-50 border-l-4 border-green-600 p-4 rounded">
                    <h3 className="font-bold text-green-900 mb-2">Project Structure</h3>
                    <pre className="text-sm text-gray-700 bg-white p-3 rounded overflow-x-auto">
{`src/main/java/com/bajaj/webhook/
├── BajajWebhookApplication.java
├── service/
│   └── WebhookService.java
└── model/
    ├── WebhookRequest.java
    ├── WebhookResponse.java
    └── SolutionRequest.java`}
                    </pre>
                  </div>
                </div>
              )}

              {activeTab === 'pom' && (
                <div className="space-y-4">
                  <h2 className="text-2xl font-bold text-gray-800 mb-4">pom.xml</h2>
                  <pre className="bg-gray-900 text-green-400 p-4 rounded-lg overflow-x-auto text-sm">
{`<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.0</version>
        <relativePath/>
    </parent>
    
    <groupId>com.bajaj</groupId>
    <artifactId>webhook-challenge</artifactId>
    <version>1.0.0</version>
    <name>Bajaj Finserv Webhook Challenge</name>
    
    <properties>
        <java.version>17</java.version>
    </properties>
    
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-webflux</artifactId>
        </dependency>
        
        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-databind</artifactId>
        </dependency>
    </dependencies>
    
    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>`}
                  </pre>
                </div>
              )}

              {activeTab === 'properties' && (
                <div className="space-y-4">
                  <h2 className="text-2xl font-bold text-gray-800 mb-4">application.properties</h2>
                  <pre className="bg-gray-900 text-green-400 p-4 rounded-lg overflow-x-auto text-sm">
{`# Application Configuration
spring.application.name=bajaj-webhook-challenge
server.port=8080

# Logging
logging.level.com.bajaj=DEBUG
logging.level.org.springframework.web=INFO`}
                  </pre>
                </div>
              )}

              {activeTab === 'main' && (
                <div className="space-y-4">
                  <h2 className="text-2xl font-bold text-gray-800 mb-4">BajajWebhookApplication.java</h2>
                  <pre className="bg-gray-900 text-green-400 p-4 rounded-lg overflow-x-auto text-sm">
{`package com.bajaj.webhook;

import com.bajaj.webhook.service.WebhookService;
import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;

@SpringBootApplication
public class BajajWebhookApplication {

    public static void main(String[] args) {
        SpringApplication.run(BajajWebhookApplication.class, args);
    }

    @Bean
    public CommandLineRunner run(WebhookService webhookService) {
        return args -> {
            System.out.println("Starting Bajaj Finserv Webhook Challenge...");
            webhookService.executeChallenge();
        };
    }
}`}
                  </pre>
                </div>
              )}

              {activeTab === 'service' && (
                <div className="space-y-4">
                  <h2 className="text-2xl font-bold text-gray-800 mb-4">WebhookService.java</h2>
                  <pre className="bg-gray-900 text-green-400 p-4 rounded-lg overflow-x-auto text-sm">
{`package com.bajaj.webhook.service;

import com.bajaj.webhook.model.SolutionRequest;
import com.bajaj.webhook.model.WebhookRequest;
import com.bajaj.webhook.model.WebhookResponse;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.http.HttpHeaders;
import org.springframework.http.MediaType;
import org.springframework.stereotype.Service;
import org.springframework.web.reactive.function.client.WebClient;
import reactor.core.publisher.Mono;

@Service
public class WebhookService {

    private final WebClient webClient;
    private final ObjectMapper objectMapper;

    public WebhookService() {
        this.webClient = WebClient.builder().build();
        this.objectMapper = new ObjectMapper();
    }

    public void executeChallenge() {
        try {
            // Step 1: Generate Webhook
            System.out.println("\\n=== Step 1: Generating Webhook ===");
            WebhookResponse webhookResponse = generateWebhook();
            
            System.out.println("Webhook URL: " + webhookResponse.getWebhook());
            System.out.println("Access Token: " + webhookResponse.getAccessToken());

            // Step 2: Solve SQL Problem
            System.out.println("\\n=== Step 2: Solving SQL Problem ===");
            String sqlQuery = solveSqlProblem(webhookResponse.getRegNo());
            System.out.println("Final SQL Query:\\n" + sqlQuery);

            // Step 3: Submit Solution
            System.out.println("\\n=== Step 3: Submitting Solution ===");
            submitSolution(webhookResponse.getWebhook(), 
                         webhookResponse.getAccessToken(), 
                         sqlQuery);
            
            System.out.println("\\n=== Challenge Completed Successfully! ===");

        } catch (Exception e) {
            System.err.println("Error during challenge execution: " + e.getMessage());
            e.printStackTrace();
        }
    }

    private WebhookResponse generateWebhook() {
        String url = "https://bfhldevapigw.healthrx.co.in/hiring/generateWebhook/JAVA";
        
        WebhookRequest request = new WebhookRequest();
        request.setName("John Doe");  // REPLACE WITH YOUR NAME
        request.setRegNo("REG12347");  // REPLACE WITH YOUR REG NUMBER
        request.setEmail("john@example.com");  // REPLACE WITH YOUR EMAIL

        return webClient.post()
                .uri(url)
                .header(HttpHeaders.CONTENT_TYPE, MediaType.APPLICATION_JSON_VALUE)
                .body(Mono.just(request), WebhookRequest.class)
                .retrieve()
                .bodyToMono(WebhookResponse.class)
                .block();
    }

    private String solveSqlProblem(String regNo) {
        // Extract last 2 digits from registration number
        String lastTwoDigits = regNo.replaceAll("\\\\D", "").substring(
            Math.max(0, regNo.replaceAll("\\\\D", "").length() - 2)
        );
        int lastDigit = Integer.parseInt(lastTwoDigits) % 10;

        System.out.println("Registration Number: " + regNo);
        System.out.println("Last Two Digits: " + lastTwoDigits);
        System.out.println("Assigned Question: " + (lastDigit % 2 == 0 ? "Q2 (Even)" : "Q1 (Odd)"));

        if (lastDigit % 2 == 0) {
            // EVEN - Question 2
            return solveQuestion2();
        } else {
            // ODD - Question 1
            return solveQuestion1();
        }
    }

    private String solveQuestion1() {
        // Question 1: Find patients with diagnosis 'Hypertension' 
        // who have appointments scheduled after '2024-12-01'
        return "SELECT p.patient_id, p.name, p.age, p.gender, " +
               "a.appointment_date, a.diagnosis " +
               "FROM patients p " +
               "INNER JOIN appointments a ON p.patient_id = a.patient_id " +
               "WHERE a.diagnosis = 'Hypertension' " +
               "AND a.appointment_date > '2024-12-01' " +
               "ORDER BY a.appointment_date;";
    }

    private String solveQuestion2() {
        // Question 2: Find total number of appointments per doctor
        // ordered by appointment count descending
        return "SELECT d.doctor_id, d.name, d.specialization, " +
               "COUNT(a.appointment_id) as total_appointments " +
               "FROM doctors d " +
               "LEFT JOIN appointments a ON d.doctor_id = a.doctor_id " +
               "GROUP BY d.doctor_id, d.name, d.specialization " +
               "ORDER BY total_appointments DESC;";
    }

    private void submitSolution(String webhookUrl, String accessToken, String sqlQuery) {
        SolutionRequest solution = new SolutionRequest();
        solution.setFinalQuery(sqlQuery);

        String response = webClient.post()
                .uri(webhookUrl)
                .header(HttpHeaders.AUTHORIZATION, accessToken)
                .header(HttpHeaders.CONTENT_TYPE, MediaType.APPLICATION_JSON_VALUE)
                .body(Mono.just(solution), SolutionRequest.class)
                .retrieve()
                .bodyToMono(String.class)
                .block();

        System.out.println("Submission Response: " + response);
    }
}`}
                  </pre>
                </div>
              )}

              {activeTab === 'models' && (
                <div className="space-y-4">
                  <h2 className="text-2xl font-bold text-gray-800 mb-4">Model Classes</h2>
                  
                  <h3 className="text-xl font-semibold text-gray-700 mt-6">WebhookRequest.java</h3>
                  <pre className="bg-gray-900 text-green-400 p-4 rounded-lg overflow-x-auto text-sm">
{`package com.bajaj.webhook.model;

public class WebhookRequest {
    private String name;
    private String regNo;
    private String email;

    // Getters and Setters
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    
    public String getRegNo() { return regNo; }
    public void setRegNo(String regNo) { this.regNo = regNo; }
    
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}`}
                  </pre>

                  <h3 className="text-xl font-semibold text-gray-700 mt-6">WebhookResponse.java</h3>
                  <pre className="bg-gray-900 text-green-400 p-4 rounded-lg overflow-x-auto text-sm">
{`package com.bajaj.webhook.model;

public class WebhookResponse {
    private String webhook;
    private String accessToken;
    private String regNo;

    // Getters and Setters
    public String getWebhook() { return webhook; }
    public void setWebhook(String webhook) { this.webhook = webhook; }
    
    public String getAccessToken() { return accessToken; }
    public void setAccessToken(String accessToken) { this.accessToken = accessToken; }
    
    public String getRegNo() { return regNo; }
    public void setRegNo(String regNo) { this.regNo = regNo; }
}`}
                  </pre>

                  <h3 className="text-xl font-semibold text-gray-700 mt-6">SolutionRequest.java</h3>
                  <pre className="bg-gray-900 text-green-400 p-4 rounded-lg overflow-x-auto text-sm">
{`package com.bajaj.webhook.model;

public class SolutionRequest {
    private String finalQuery;

    // Getters and Setters
    public String getFinalQuery() { return finalQuery; }
    public void setFinalQuery(String finalQuery) { this.finalQuery = finalQuery; }
}`}
                  </pre>
                </div>
              )}

              {activeTab === 'build' && (
                <div className="space-y-4">
                  <h2 className="text-2xl font-bold text-gray-800 mb-4">Build & Submit Instructions</h2>
                  
                  <div className="bg-blue-50 border-l-4 border-blue-600 p-4 rounded mb-4">
                    <h3 className="font-bold text-blue-900 mb-2">Step 1: Update Your Details</h3>
                    <p className="text-gray-700">In WebhookService.java, replace:</p>
                    <ul className="list-disc list-inside text-gray-700 mt-2">
                      <li>name: "John Doe" → Your actual name</li>
                      <li>regNo: "REG12347" → Your registration number</li>
                      <li>email: "john@example.com" → Your email</li>
                    </ul>
                  </div>

                  <div className="bg-green-50 border-l-4 border-green-600 p-4 rounded mb-4">
                    <h3 className="font-bold text-green-900 mb-2">Step 2: Build JAR File</h3>
                    <pre className="bg-gray-900 text-green-400 p-3 rounded mt-2">
{`# Clean and build the project
mvn clean package

# JAR will be created at:
# target/webhook-challenge-1.0.0.jar`}
                    </pre>
                  </div>

                  <div className="bg-purple-50 border-l-4 border-purple-600 p-4 rounded mb-4">
                    <h3 className="font-bold text-purple-900 mb-2">Step 3: Test Locally</h3>
                    <pre className="bg-gray-900 text-green-400 p-3 rounded mt-2">
{`# Run the JAR file
java -jar target/webhook-challenge-1.0.0.jar

# You should see:
# - Webhook generation
# - SQL query based on your regNo
# - Submission response`}
                    </pre>
                  </div>

                  <div className="bg-orange-50 border-l-4 border-orange-600 p-4 rounded mb-4">
                    <h3 className="font-bold text-orange-900 mb-2">Step 4: Push to GitHub</h3>
                    <pre className="bg-gray-900 text-green-400 p-3 rounded mt-2">
{`# Initialize repository
git init
git add .
git commit -m "Bajaj Finserv Webhook Challenge"

# Create repo on GitHub, then:
git remote add origin https://github.com/YOUR-USERNAME/bajaj-webhook-challenge.git
git branch -M main
git push -u origin main

# Upload JAR to GitHub Releases:
# 1. Go to your repo → Releases → Create new release
# 2. Upload target/webhook-challenge-1.0.0.jar
# 3. Get the download link`}
                    </pre>
                  </div>

                  <div className="bg-red-50 border-l-4 border-red-600 p-4 rounded">
                    <h3 className="font-bold text-red-900 mb-2">Step 5: Submit Form</h3>
                    <p className="text-gray-700 mb-2">Go to: <code className="bg-white px-2 py-1 rounded">https://forms.office.com/r/WFzAwgbNQb</code></p>
                    <p className="text-gray-700">Provide:</p>
                    <ul className="list-disc list-inside text-gray-700 mt-2">
                      <li>GitHub repo URL (e.g., https://github.com/username/bajaj-webhook-challenge.git)</li>
                      <li>JAR download link from GitHub Releases</li>
                    </ul>
                  </div>

                  <div className="bg-yellow-50 border-l-4 border-yellow-600 p-4 rounded mt-4">
                    <h3 className="font-bold text-yellow-900 mb-2">⚠️ Important Checklist</h3>
                    <ul className="space-y-1 text-gray-700">
                      <li>✓ Replaced name, regNo, and email in code</li>
                      <li>✓ SQL queries match your assigned question (odd/even)</li>
                      <li>✓ JAR file builds successfully</li>
                      <li>✓ Application runs without errors</li>
                      <li>✓ GitHub repository is public</li>
                      <li>✓ JAR file uploaded to GitHub Releases</li>
                      <li>✓ Both links submitted in the form</li>
                    </ul>
                  </div>
                </div>
              )}
            </div>
          </div>
        </div>

        <div className="mt-6 text-center text-gray-600 text-sm">
          <p>💡 Tip: Make sure to test your application locally before submitting!</p>
        </div>
      </div>
    </div>
  );
}
