<img width="1120" height="332" alt="ArchitectureUpdated" src="https://github.com/user-attachments/assets/3ebe8350-1dfd-4175-8058-01f013e65270" />

It is a microservices architecture, the services are the following:

-> openCTI service: a locally running instance of the openCTI platform, users use this platform to gather information; in our case, we used the rss ingestion functionalities of the platform to add a link to an rss source (in our case it was BleepingComputer), This platform also supports different data connectors, we leveraged the AlienVault connector to get more data. This is the platform that we secured using a proxy server as per the client's requirements.

-> rss-feed-source-task ingests data from openCTI thanks to their exposed graphql api. It processes the information and updates the local databases properly. This service is a springBoot application, and although it supports testing, our testing focus wasn't on it. 

-> web-scraping: As the name suggests, it scraps article content from the links that the rss-feed-source service gathered from openCTI, and saves that to the required databases tables.

-> Feature-extractor and the article-enricher: These services were developed by the previous capstone group and we didn't change them, but we leveraged the data they produce. The first one extracts IOCs from the articles, and the second one is an ml model that is able to classify an article. (Malware, AI, Data Leak)

-> Rest-api is standing between the dbs and the front end (CRH-Site), it exposes different endpoints and handles the business logic. 

-> email-service is a python api that is emailing reports to users.

-> LLM is the locally run Llama model that handles the chatbot's functionalities and builds a context from the articles' summaries.

One service isn't shown here, it is the article-summarizer, it is a newly added batch service that summarizes an article from the content the web-scraper was able to extract. Some links do not support seamless scraping, and in that case, we fallback to the description field provided by the openCTI platform.  

### Leveraged Technologies

**Frontend:**

Web framework (Angular)
Integration of visualization libraries (TailwindCSS, or radixUI)
Authentication system implemented 

**Backend:**

Java SpringBoot
Swagger (for RestAPI) to handle communication with the frontend
Integration with OpenCTI for relational database architecture to store and manage IOCs (Indicators of Compromise)
Database: Relational & non-relational databases for storing user data, reports, and analytics. (MongoDB, Postgres)

**Data manipulation:** 
Python and its libraries

**Data Ingestion and Business Logic:**
SpringBoot


**Cloud Deployment:**

Hosted on AWS using EC2 for backend servers and S3 for static content (frontend assets, reports)
Secure deployment pipelines using AWS CodePipeline or CI/CD tools like GitHub Actions.

**Notes:**
As for the integration with open cti, we had to work a lot on testing their graphql api: 
<pre> ``` 
query getAllReports {
  reports(filters: {
    mode: and
    filters: {
      key: "source_name",
      values: "AlienVault",
      operator: not_contains
    }
    filterGroups:[]
  })
  {# this is type ReportConnection
    edges { #type ReportEdge
      node { # type report
        standard_id
        created_at
        externalReferences { # ExternalReferenceConnection
          edges {#ExternalReferenceEdge
            node { #ExternalReference
              source_name
              url
              # updated_at
              # description
              # references { # StixObjectOrStixRelationshipConnection
              # 	edges {  #StixObjectOrStixRelationshipEdge
              # 		node {
                    
                    
              #     } 
              #   }
              # } dont use this for now 
            }  
          }
            #cursor 
          }
          #pageInfo
        objectLabel {
          value
        }
        confidence
        name
        description
        published
 
        }  
      }
      #cursor here
    }
    #pageInfo here
  }


################################################################
# this does get the article link + the article name (for alien vault, the article name is always alienvault, why?? :/)
query getExtReferences {
  externalReferences(
    first: 10,
    orderBy:source_name,
    orderMode:desc,
    filters: {
      mode:and
      filters: [{
        key:"source_name",
        values:"microsoft",
        operator:contains
      }]
      filterGroups:[]
    }) 
  {
    edges {
      node {
        source_name
        url
      }
    }
    pageInfo { # basically are we done or not
      hasNextPage
      endCursor
    }
  }
}



##########################################################################
query testLabels {
  labels {
    edges {
      node {
        value
        color 
      }
      
    }
  }
  
  
}



################################################################################
query testAttacks {
  attackPatterns {
    edges {
      node {
        objectLabel {
          value
        }
        externalReferences {
          edges {
            node {
              source_name
              url
            }
            
          }
          
        }
        
      }
      
    }
    
  }
}

######################################################################################
query testLocations {
  locations(
    filters: {
    mode: and
    filters: {
      key: "name",
      values: "Canada",
      operator: contains
    }
    filterGroups:[]})
  {
    edges {
      node {
        name
        reports {
          edges {
            node {
              name
              externalReferences {
                edges {
                  node {
                    source_name
                    url
                  }
                }
              }
              
              
            }
          }
          
        }
        

        
      }
      
    }
    
  }
  
}



######################################################################3
query testMalwares {
  malwares {
    edges {
      node {
        name
        reports {
          edges {
            node {
              name
              description
              externalReferences {
                edges {
                  node {
                    source_name
                    url
                    
                  }
                }
              }
            }
          }
          
        }
        
      }
    }
    
     
  } 
}




#############################################################################

query testVulnerabilities {
  vulnerabilities {
    edges {
      node {
        name
      }
    }
    
  }
}



############################################################
query GetIOCs {
  indicators {
    edges {
      node {
        id
        pattern
        name
        reports {
          edges {
            node {
              externalReferences {
                edges {
                  node {
                    source_name
                    url
                  }
                }
              }
            }
          }
          
        }
        
      }
    }
  }
}
<pre> ``` 


