# Welcome to jEDI Master
I would like to personally welcome you to the jEDI Master Project! We are truly excited that you are here and have decided to contribute to our Project. This Project aims to become the *defacto standard* for Electronic Data Interchange and Enterprise Resource Planning and Management systems, especially for the manufacturing industry. Let me start by telling you a little about who we are...

## Integrity Solutions
We are a Christian company that has been in the wireless communications, GIS/Mapping, Network/IPSEC and access control/security industries for quite a while, in the Central Illinois USA area. We were tasked by a few of our clients to come up with an Electronic Data Interchange (EDI) "patch" for the Enterprise Resource Planning (ERP) systems that our clients were using. Therefore, Aaron (the founder of Integrity Solutions) wrote a quick and dirty program, called EDIMapper, in Visual Basic 6.0, that parsed the EDI transmission files and put the information into the forms that the information described, then printed them out to hard copy for a user to manually enter into the company's database server.

However, this violated the integrity of EDI B2B communications, which were created to remove the data input errors that may occur due to the data entry person "fat-fingering" the keyboard. All of us in the IT industry can relate to those issues, I mean, think of how many times you type "teh" when meaning to type "the"...

Aaron spoke to me (Sean) about this issue because he had heard that I was a programmer. Then he hired me to create a new version of EDIMapper that would parse the EDI transmission files and put the data straight into the database server. I started working on this system for him and got to the point that I was ready to start mapping the data to the database. He invited me to one of his client's location to look at the database server structure so that I could plan the proper mapping strategy.

Once I looked at the database behind the ERP that all of Aaron's clients are running, I told him that it was not possible to make the mappings work.

The company that had created the ERP that these clients are using had promised them that EDI support would be added into the system by 2007. However, the company discovered the complexity of EDI when mapping it to data structures and so, broke their promise and have never created the EDI support. Therefore, our clients were out $1.2 to $1.5 million dollars for the license of the ERP, as well as the $50,000+ dollars for the annual maintenance fees they charge our clients.

When I looked at the data structures, I discovered the following issues:

1. Of the thousands of fields in the database, the only fields that were required to be non-null were the fields that the ERP used internally
2. Most of the fields were set up to hold string data, regardless of the format in which the data should be stored
3. The database was unnecessarily overly complex
4. The database tables had **no** relationships to one another, therefore there was **no** data integrity enforcement taking place

After noticing all of this, I conferred with Aaron and we decided that the best solution to our clients' problems was for us to create an EDI automation solution that would serve as the foundation for a better designed and developed Enterprise Resource Management (ERM) system.

That is where jEDI Master came to be born...

## Where We are Now
After Aaron and I decided to create our own EDI/ERM solution from the ground up, Aaron asked me to come on as a partner in his company and lead the software development side of the business. I agreed and started planning the best way to create:

a) the EDI automation system; and   
b) the ERM that will be built upon that foundation.

After looking at many factors and discussing them with Aaron, we have decided that our best option is to build the jEDI Master EDI/ERM on the NetBeans platform, as a rich client application. By doing this, we will not need to worry about all of the plumbing code that would need to be written to create a windowing system, as that is handled very well by the NetBeans Platform APIs. Therefore, we could concentrate on the business logic of the project and get a deliverable application built a lot quicker.

## The Future for Us
Currently, we are in the start-up and planning stage of the development process, but we are constantly looking to the future. Our goal is to have a fully-functional EDI Automation system completed before August, 2018. We have set this deadline because of the huge manufacturing trade show that will be held that month in Chicago, IL. We are praying to unveil our base system at that show, so much so that we have already reserved space for the show, even though we don't have much code written yet.

What we would like to be able to unveil at the trade show in 2018 is, not only the EDI Automation system, but also, at least, some of our ERM as well. These goals are very large, but we believe that they are also achievable, provided we can put together the right team for this project.

## Contributing
The EDI Automation system will be created and deployed as an Open Source Software (OSS) project, released under the GNU General Public License (GPL) version 3.0. This project aims to be used by *all* manufacturing companies that rely upon EDI for their B2B communications. Once we have a user base, we will be selling the ERM system that is built upon the EDI Automation foundation. This is possible because, again, we are building our Project on the NetBeans Platform, so all of our ERM features will be built as Modules that can be plugged into our EDI Automation system.

If you would like to contribute to the development of our EDI Automation system, please, drop me a line at [PekinSOFT at outlook dot com](mailto:PekinSOFT@outlook.com?subject=Contribute). Furthermore, we are seeking 1 to 4 more employees and all of the interns that we can get. If you are interested in employment/internship with us, just click the email link above and forward me your resume.

## Where to Go from Here
Now that you know a bit about us and our Project, please check out the other documentation on this Wiki.

If you are interested in contributing, please review the Contribute Wiki page for information.

Our coding guidelines are available for review on the Coding Requirements Wiki page.

For reference materials for the EDI transmission sets, please look at our References repository, once it is set up.

## Conclusion
We look forward to any contributions that you would like to make and are very excited that you are interested in our Project. We look forward to hearing from you soon. Also, I just want to once again welcome you to the Integrity Solutions jEDI Master Project!

Sean Carrick   
VP Software Development   
Integrity Solutions   
