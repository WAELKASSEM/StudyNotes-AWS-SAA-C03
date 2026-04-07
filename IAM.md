identity access management

---
#Iam #Sts #ControlTower #Iam-Access-Advisor #Iam-Credentials-Report #Organizations #Iam-Identity-Center

---
### Related Services

* **AWS STS** (AWS Security Token Service):  provides a mechanism for issuing existing users with temporary credentials that grant access to additional resources. To be used in the following scenarios :
	*  Short-lived access to privileged AWS resources
	* Accessing AWS within applications
	* Identity federation scenarios
	* Cross-account and delegated access
* **IAM Access Advisor** (user-level)
	* Access advisor shows the service permissions granted to a user and when those services were last accessed.
	* You can use this information to revise your policies.
* **IAM Credentials Report** (account-level) : A report that lists all your account's users and the status of their various credentials.
* **AWS Organizations** : Cross account management for consolidated billing. Main account + member account. an account can be a member for one organization.
	* Organizations Unit Topologies : 
		* Business unit wise : Sale Organization , Finance Organization
		* Environment unit : Dev, staging, production
		* Project Unit : App OU, Another APP OU
* **IAM Identity Center** :
	* One login (single sign-on) for all your : AWS accounts in AWS Organizations, and other apps
	* You attach Permission Sets to your account through IAM identity center. and each permission set is for an OU
	* it's an ABAC system
	* Also Application Assignments for many **SAML 2.0** applications.
	* A user logs into IAM Identity Center → sees all assigned AWS accounts and applications → selects an account → assumes a role based on the permission set → accesses AWS Console/CLI → permissions are governed by RBAC and optionally ABAC.
* **Control Tower** : Easy way to set up and govern a secure and compliant multi-account AWS environment based on best practices
	* Guardrails
		* Preventive Guardrail – using SCPs (e.g., Restrict Regions across all your accounts)
		*  Detective Guardrail – using AWS Config (e.g., identify untagged resources)


---
### Some Condition Keys

* aws:PrincipalOrgID condition key in your resource-based policies to more easily restrict access to IAM principals from accounts in your AWS organization. 
```json
"Condition": {"StringEquals": {"aws:PrincipalOrgID": [ "o-yyyyyyyyyy" ]} }
```
* aws:RequestedRegion
* aws:SourceIp
* aws:MultiFactorAuthPresent
* ec2:ResourceTag

---
### Notes

* AWS SSO can only be enabled from console
* IAM Principal : account/user/role to which this policy applied to
* AWS Service Control Policies (SCPs) : are used to control the maximum available permissions for IAM users and roles within an AWS organization. They do not grant permissions but instead act as a filter over the permissions that can be exercised within an AWS account.
*  IAM Permission Boundaries are supported for users and roles **(not groups)**
	*  Advanced feature to use a managed policy to set the maximum permissions an IAM entity can get.
	* it's a pool of permissions for certain users/roles.... a user can select a set or all permissions from this pool only.
* Session Principal : role session or Iam federated user session

---
### Microsoft Active Directory

* **AWS Managed Microsoft AD** : Create your own AD in AWS, manage users locally MFA
* **AD Connector** : Directory Gateway (proxy) to redirect to on- premises AD, supports MFA
* **Simple AD** : AD-compatible managed directory on AWS . Cannot be joined with on-premises AD