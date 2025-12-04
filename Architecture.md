<img width="468" alt="Architecture1" src="https://github.com/user-attachments/assets/851dcfdd-02a6-4c5d-a706-23f96fa979b2" />
<img width="1120" height="332" alt="ArchitectureUpdated" src="https://github.com/user-attachments/assets/3ebe8350-1dfd-4175-8058-01f013e65270" />


**Frontend:**

Web framework (Angular)
Integration of visualization libraries (TailwindCSS, or radixUI)
Authentication system implemented

**Backend:**

Python & Java
Swagger (for RestAPI) to handle communication with the frontend
Integration with OpenCTI for relational database architecture to store and manage IOCs (Indicators of Compromise)
Database: Relational & non-relational databases for storing user data, reports, and analytics. (MongoDB, Postgres)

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


