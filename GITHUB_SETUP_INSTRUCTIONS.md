# GitHub Repository Setup Instructions

## Step 1: Create New Repository on GitHub

1. Go to https://github.com/new
2. Fill in repository details:
   - **Repository name:** `tbusd-defensive-publications`
   - **Description:** "Defensive publications for TBUSD stablecoin innovations (CC0 Public Domain)"
   - **Visibility:** ✅ **Public** (CRITICAL - must be public for prior art)
   - **Initialize:** Do NOT initialize with README (we have our own)
3. Click "Create repository"

## Step 2: Upload Files to Repository

### Option A: Command Line (Recommended)

```bash
cd /home/josh/Dropbox/Businesses/StableCoin/stablecoin/tbusd_v13/github_defensive_publication

# Initialize git repository
git init

# Add all files
git add .

# Create initial commit with timestamped message
git commit -m "Initial publication: Cross-chain recovery defensive publication (Oct 24, 2025)

Establishes prior art for manual cross-chain token recovery system.
Published under CC0 (Public Domain) license.

Publication date: 2025-10-24
"

# Add remote (replace with your actual GitHub repo URL)
git remote add origin https://github.com/jkm1317/tbusd-defensive-publications.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Option B: GitHub Web Interface

1. Go to your new repository
2. Click "uploading an existing file"
3. Drag and drop ALL files from this directory:
   - `README.md`
   - `LICENSE`
   - `publications/` folder (with all contents)
4. Commit message: "Initial publication: Cross-chain recovery defensive publication (Oct 24, 2025)"
5. Click "Commit changes"

## Step 3: Verify Publication

1. Go to your repository: https://github.com/jkm1317/tbusd-defensive-publications
2. Verify all files are present:
   - ✅ README.md displays correctly
   - ✅ LICENSE is present
   - ✅ publications/cross_chain_recovery/DEFENSIVE_PUBLICATION_Cross_Chain_Recovery.md is accessible
3. Check commit timestamp (this establishes prior art date)

## Step 4: Create Release (Optional but Recommended)

1. Go to repository → Releases → "Create a new release"
2. Tag version: `v1.0-cross-chain-recovery`
3. Release title: "Cross-Chain Recovery Defensive Publication (Oct 24, 2025)"
4. Description:
   ```
   First defensive publication establishing prior art for manual cross-chain token recovery.

   **Published:** October 24, 2025
   **License:** CC0 (Public Domain)

   Read the full publication:
   https://github.com/jkm1317/tbusd-defensive-publications/blob/main/publications/cross_chain_recovery/DEFENSIVE_PUBLICATION_Cross_Chain_Recovery.md
   ```
5. Click "Publish release"

## Step 5: Update CLAUDE.md Checklist

After publishing, update the checklist in:
- `/home/josh/CLAUDE.md` (Defensive Publication section)
- `/home/josh/.claude/skills/tbillusd-context/SKILL.md` (Publication Plan section)

Change:
```
- [ ] **GitHub repository** (github.com/jkm1317/tbusd-defensive-publications) - public repo
```

To:
```
- [x] **GitHub repository** ✅ Published: https://github.com/jkm1317/tbusd-defensive-publications
      Publication date: 2025-10-24
      Commit: [commit-hash]
```

## Step 6: Get Repository URL for Other Publications

You'll need this URL for:
- Blog post (update link placeholders)
- Twitter announcement
- IP.com submission
- arXiv submission

**Repository URL:** https://github.com/jkm1317/tbusd-defensive-publications

**Direct link to publication:** https://github.com/jkm1317/tbusd-defensive-publications/blob/main/publications/cross_chain_recovery/DEFENSIVE_PUBLICATION_Cross_Chain_Recovery.md

---

## Troubleshooting

**Q: "Repository name already exists"**
A: Someone else took the name. Use `tbusd-defensive-pubs` or similar variant.

**Q: "Large file warning"**
A: The markdown file should be <500KB. If PDF is added later, ensure it's <25MB.

**Q: "How do I verify the timestamp?"**
A: Go to commit history → Click on commit → Timestamp shown in top right

**Q: "Can I update the publication later?"**
A: Yes, but keep original with timestamp. Create v1.1, v1.2, etc. for corrections.

---

**Next steps after GitHub publication:**
1. ✅ Update blog post with GitHub URL
2. ✅ Submit to IP.com (reference GitHub URL)
3. ✅ Submit to arXiv (reference GitHub URL)
4. ✅ Post Twitter announcement with GitHub link
