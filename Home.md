Welcome to the HybridConfigcheck wiki for Hybrid Configuration collection script!

**Disclaimer**
This script is NOT an official Microsoft tool. Therefore use of the tool is covered exclusively by the license associated with this github repository.
THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

Description
    Gathers data related to Exchange Hybrid configurations including: mailflow connectors, free/busy sharing & OAuth.

Notes
    Script name: hybridConfigCollection.ps1
    Created by: Felix E. Garcia - felgar@microsoft.com

    Requirements:
    -Powershell should to be 'Run As Administrator'.
    -Script assumes Kerberos Auth is enabled on-prem.

General Notes:
    -Supports EXO V2 Powershell module
    -Details collected for Exchange certificates will be limited due to remote powershell limitations. If more Exchange cert data is needed go ahead and run the 'Get-ExchangeCertificate' cmdlet locally on the desired server.

   You can run the script on any domain-joined machine via a regular Powershell window (as admin) (not Exchange Mgmt Shell).    
   The script will first prompt you on whether you wish to collect on-premises Exchange data. Once complete (or if you answer 'no'), it will ask whether you wish to collect Exchange Online data. 
   Once complete, it will display the location of collection data. Some files will be in '.xml' format and some in text files. In some cases, data is sent to both formats for flexibility.

   When connecting to Exchange Online, the script will attempt to import the EXO V2 powershell module; if this fails it will fallback to the legacy, Basic Auth remote method.
   When connecting to Azure AD in order to collect OAuth some settings, the script will attempt to import the AzureADPreview powershell module; if this fails it will continue with other operations and this will require manual collection.

    ::Updates::
    **Aug 2020**
    --Modified output file creation
    **Sept 2020**
    --Added HCW log parsing for 'Set-' cmdlets
    --Added EWS Collection function to search for specific servers
    **Oct 2020**
    --Added Exch certificate collection function
    --Added 'New-' cmdlet search within HCW logs
    **Nov 2020**
    --Modified folder creation 'Test-Path' functions
    **Dec 2020**
    --Added MSOL/AAD data collection for OAuth configs
    **Jan 2021**
    --Added HCW log parsing for 'Remove-' cmdlets
    --Added additional 'Get-' commands to be pull
    **Feb 2021**
    --Added 'Get-FederatedOrganizationIdentifier' collection in EXO