# NC² License 0.1 Draft

**Public review draft**　Publication of this text alone does not license any software.

**Material terms**　The general grant is noncommercial. Sections 3–6 govern changes, processing and model training. Sections 7–8 govern automatic termination, cure periods and disclaimers.

## 1. Subject Matter and Grant

**1.1** A “Licensor” is a rights holder making a grant by adoption notice or under Section 3.3. The notice must identify the project, release or commit, scope and Licensors. “Covered Material” includes code, compiled forms and other material expressly and validly licensed under this version in the notice, successive Modified Versions and protected parts of each. Separately licensed third-party parts are excluded. Alternative grants of the same right may be chosen. Distinct rights must be obtained separately.

**1.2** A changed version is a “Modified Version” if it retains protected content from Covered Material and the law requires permission to make the changes, copy the result or distribute it. Compilation or format conversion alone is not a modification. Packaging or linking alone does not subject independent components to this license.

**1.3** Each Licensor makes a standing offer directly to every recipient. Subject to this license and within the copyright and related rights it controls, each Licensor grants the Licensee a worldwide, nonexclusive, royalty-free, non-sublicensable license to copy, run, compile, modify, translate and distribute Covered Material for noncommercial purposes. The grant is irrevocable for the term of those rights, subject to Section 7.

**1.4** The grant of sui generis database rights covers extraction and reuse of all or a substantial part only for noncommercial purposes under Section 1.3 or as expressly permitted by Sections 4 and 5, subject to Section 6. Incorporation into a new or existing database in which the Licensee holds such rights subjects only those rights in the whole database to Modified Version terms, leaving individual entries unaffected.

## 2. Noncommercial Use

**2.1** Each use is assessed separately. “Noncommercial use” means use whose primary purpose is neither commercial advantage nor monetary compensation. Use primarily to cut business costs, improve business efficiency or develop paid products is commercial. Identity, fees or distribution alone do not determine purpose.

**2.2** Public-interest projects may accept and acknowledge voluntary support. Purpose is assessed in light of promised promotion, custom features, data exchanges and third-party payments. Transactions and subsequent uses are assessed separately.

## 3. Distribution and Licensing of Changes

**3.1** “Distribution” includes making Covered Material public, including online, or supplying copies privately to another individual, legal entity or independent organization, including a group affiliate. Internal work by one entity’s personnel and server-only execution without external delivery are excluded. Delivery of client-side code is assessed separately.

**3.2** Distributors must give reasonable credit, preserve copyright, license, disclaimer and change notices, and keep the original link where practicable. They must state whether the material differs from the most recent base version distributed under this section or, if none, the version identified in the adoption notice. Any changes and their authors and licensors, where applicable, must be identified. **They must name this license and version and provide the Chinese and English texts, each in full or by stable link.** Documentation or an in-app notice suffices. Where practicable, distributors must remove personal credits as requested by the rights holder, preserving other notices. They must not imply endorsement.

**3.3** By distributing a Modified Version, the distributor makes a standing offer of this entire license directly to all present and future recipients for changes it controls. For other changes the distributor must first secure and identify equivalent direct offers from the rights holders or remove the changes. Changes that introduce no new protected rights or already carry equivalent direct offers require neither further licensing nor removal. Return by a processor under instructions is not prior Distribution.

**3.4** **The distributor may supply binaries without source code.** It must not impose additional terms or technical measures that restrict recipients’ exercise of the rights granted by this license.

## 4. Processing on Behalf of a Licensee

**4.1** Licensees may use third-party tools or engage processors for authorized tasks. Tools and processing services may be provided for a fee. Clients and processors at all tiers may submit, pass to subcontractors and return material as necessary under direct grants. Processors may copy, run inference, modify, translate, compile, execute, store and distribute only as necessary and instructed. Independent use or operation of paid products outside the task is excluded. For Distribution on a client’s behalf, only the client is the distributor under Section 3 and its purpose governs. The processor must include the client’s notices. Delivery alone does not license the processor’s own changes. Section 5.2 governs commissioned training.

**4.2** Section 3 excludes submission, transfers to subcontractors and return solely for processing. Return alone neither assigns nor licenses new work. Law and agreement govern ownership and use. Entrusted copies may be used only for the assigned task. Processors must not train on Section 4.1 copies or their derived samples. Migration, de-identification or later contracts cannot change provenance. Independent acquisition of identical content must be demonstrable.

**4.3** Before each transfer to a processor or subcontractor for processing, its immediate client must verify its eligibility and obtain its agreement to process only as instructed, comply with Sections 4.4 and 4.5 and pass these duties down. Individuals using standard tools outside training need only reasonably review applicable terms, official guidance and available controls, without subcontractor audits. Known noncompliance bars submission.

**4.4** A party losing authority or eligibility for a task must stop that task immediately and, on learning of the loss, immediately notify its immediate client and processors. An affected downstream processor’s task authority ends when it learns of the loss or receives notice, whichever comes first. It must then stop immediately and pass notice down the chain. Until then, a good-faith processor otherwise eligible and authorized may follow prior lawful instructions, subject to Section 6.

**4.5** “Task Copies” are copies of Covered Material, derived samples and intermediates received or made for the task, excluding demonstrably independent source collections. When the task or the processor’s authority for it ends, whichever comes first, the processor must return material as agreed and promptly delete remaining Task Copies it controls. Security logs, diagnostic logs, isolated rotating backups and legally required records may be kept only as long as necessary. Standard tool providers may also retain copies with restricted access on a previously published deletion schedule for up to **30 days** from that earlier date. No retained copy may be repurposed.

## 5. Model Training Exception

**5.1** Anyone except a Restricted Party under Section 6 may download or otherwise obtain Covered Material from a lawful independent source and use it as data to update model parameters, including commercial pretraining, fine-tuning and distillation. This permits copying, cleaning, transformation, storage, synthetic sample generation, temporary deduplication indexes and validation and reward calculations directly guiding updates.

**5.2** The following terms govern commissioned training.  
(a) The client and all processors must be eligible under Section 5.1. The first acquirer in the chain must verify lawful independent origin.  
(b) Solely for the assignment, including commercial training, the parties may submit, transfer to subcontractors and return copies and intermediates within the chain as necessary. Each processor is directly licensed for Section 5.1 activities only for the client. Each processor must receive and isolate Task Copies separately, including those sent by API, and may not use them for another task.  
(c) Sections 4.2–4.5 apply. Each commissioning party must verify eligibility under Section 4.3 and secure binding terms covering these requirements and Section 7.4 remedies.

**5.3** This exception excludes running covered programs, separately using or delivering evaluations, building or using retrieval corpora or indexes, retrieval-augmented generation, inference alone, selling datasets containing Covered Material or supplying them externally outside Section 5.2. Each use is assessed separately, regardless of incidental updates or outsourcing. Returning validation results within the chain solely to guide updates directly in the same training process is not separate delivery.

**5.4** Models trained in compliance with this license may be commercialized. Training alone does not subject models or outputs to this license. Use or distribution of protected Covered Material in either still requires a lawful basis.

## 6. Restrictions on Training by Anthropic

**6.1** “Restricted Parties” are Anthropic, PBC and entities directly or indirectly controlling, controlled by or under common control with it. Others qualify only to the extent they act for or at the direction of those parties. Control means majority voting power or authority to direct management. **Commercially or otherwise, Restricted Parties receive no right under this license to train on Covered Material, prepare training data with it or run it as a training tool.**

**6.2** Licensees must not knowingly supply Covered Material directly or indirectly for a Restricted Party’s activities under Section 6.1 or expressly consent by contract, setting or feedback to its training on sessions containing Covered Material. If a Licensee knows a setting it controls will cause such supply, it must disable it, remove the material or use another method before submission. Defaults alone are not express consent. Awareness of possible scraping alone is not targeted supply.

**6.3** Restricted Parties may provide non-training services under Section 4. Unauthorized provider reuse beyond a good-faith user’s reasonable control causes no breach or loss of rights for that user if the user met its own duties. Eligibility is assessed at each act. Acquisition preserves prior compliant training but gives Restricted Parties no right to train on existing copies. This section does not restrict mere acquisition of an independently and lawfully trained model free of protected Covered Material.

## 7. Effect, Termination and Reinstatement

**7.1** Sections 4 and 5 permit commercial use only as stated. Section 6 prevails. Statutory freedoms and independent permissions remain intact. No patent, trademark, moral or other personality rights are granted. Rights holders refrain from asserting moral and other personality rights only where necessary for licensed acts and legally permissible.

**7.2** Anyone exercising granted rights accepts this license and becomes a “Licensee”. Unauthorized acts alone do not constitute acceptance. Applicable law governs the liability of those who have not accepted. If a Licensee violates any requirement or prohibition of this license or exceeds the grant without independent authority, **only that Licensee’s grants under this version for the project release or commit identified in the affected notice and its successive Modified Versions terminate immediately and automatically.** Identical files alone do not terminate other grants. New copies or renewed acceptance cannot restore lost rights. Only necessary remediation remains authorized under terminated grants.

**7.3** Subject to Section 7.4, a Licensee that stops and cures a breach within **30 days** of discovery regains its rights automatically on cure. For an organization, discovery occurs when the manager responsible for the activity or any compliance staff member first learns of the breach, whichever is earlier.  
(a) Missing credits or notices require correction of controlled copies and reasonable notice to identifiable recipients. No recall of other copies is required.  
(b) Unauthorized training requires, at a minimum, stopping training, deleting or isolating improper samples and recording the impact.  
(c) Late or incomplete cure requires written reinstatement.

**7.4** **Reinstatement must be in writing for training, data preparation or tool execution barred by Section 6.1, or for knowingly supplying Covered Material directly or indirectly for those activities by a Restricted Party.** This applies even after termination. Knowingly initiating such reuse of existing copies constitutes supply. No parameter update is required. For prohibited consent alone, withdrawal and correction of settings fall under Section 7.3.  
Licensees requiring written reinstatement under this clause must immediately stop the relevant use and supply, instruct processors to stop and, where practicable, delete or isolate improper copies. They must record affected data, models and measures, retain records until cure and resolution of known disputes and provide a summary of essential facts when seeking reinstatement.

**7.5** The relevant rights holder or its authorized representative may reinstate each grant in writing. Use of the whole requires all necessary grants. Past liability remains. Sections 4.4, 4.5, 7 and 8 and necessary definitions survive termination.  
If a Licensee distributes a Modified Version under this version of the license while its grants are terminated, Section 3.3 still creates direct offers for changes it controls, without restoring its distribution rights or retroactively authorizing that act. Existing offers remain irrevocable for the protection term for compliant downstream and future recipients despite upstream termination, discontinued Distribution or separate licensing. Termination alone does not require an audit, disclosure of secrets, destruction of model weights or retraining. Processors remain subject to Section 4.5 for Task Copies, including intermediate checkpoints from commissioned training.

## 8. Disclaimer and Interpretation

**8.1** **Unless otherwise promised, to the fullest extent permitted by law, Covered Material is provided as is without express, implied or statutory warranties, including merchantability, fitness for a particular purpose and noninfringement. Rights holders and contributors disclaim liability for losses arising from this license or use of Covered Material. Nothing in this license excludes or limits liability that cannot lawfully be excluded or limited.**

**8.2** An unenforceable provision must be adjusted only as necessary where lawful, or severed if adjustment is impossible. The remaining provisions continue in effect. Neither measure may expand training eligibility. Both language versions have equal authority. Differences must be reconciled in light of both texts, their purpose and good faith. Applicable law governs unresolved differences.
