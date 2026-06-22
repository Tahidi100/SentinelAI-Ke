# Contributing to SentinelAI-Ke

Thank you for your interest in contributing to **SentinelAI-Ke**! We welcome developers, researchers, security professionals, and community members to help build Kenya's advanced cybersecurity platform.

## 🎯 Code of Conduct

All contributors must adhere to our [Code of Conduct](CODE_OF_CONDUCT.md). We are committed to providing a welcoming and inclusive environment for all.

---

## 📋 Getting Started

### 1. Fork & Clone the Repository

```bash
# Fork the repository on GitHub
git clone https://github.com/YOUR_USERNAME/SentinelAI-Ke.git
cd SentinelAI-Ke

# Add upstream remote
git remote add upstream https://github.com/Tahidi100/SentinelAI-Ke.git
```

### 2. Set Up Development Environment

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\\Scripts\\activate

# Install dependencies
pip install -r requirements.txt
pip install -r requirements-dev.txt

# Install pre-commit hooks
pre-commit install

# Start Docker environment
docker-compose -f docker/docker-compose.yml up -d
```

### 3. Create a Feature Branch

```bash
# Fetch latest changes
git fetch upstream
git rebase upstream/main

# Create feature branch (use descriptive names)
git checkout -b feature/cie-transformer-model
# or
git checkout -b fix/dashboard-websocket-memory-leak
# or
git checkout -b docs/api-reference-update
```

---

## 🔄 Development Workflow

### Branch Naming Conventions

```
feature/[component]-[brief-description]    # New features
fix/[component]-[brief-description]        # Bug fixes
docs/[section]-[brief-description]         # Documentation
test/[component]-[brief-description]       # Tests
chore/[component]-[brief-description]      # Maintenance
```

**Examples:**
- `feature/cie-gnn-architecture`
- `fix/adf-soar-latency-issue`
- `docs/deployment-kubernetes-guide`
- `test/threat-scorer-unit-tests`

### Code Style & Standards

#### Python
- Follow **PEP 8** style guide
- Use **Black** for code formatting (line length: 88)
- Use **isort** for import sorting
- Type hints required for all functions

```bash
# Format code
black src/
isort src/

# Lint
pylint src/
mypy src/  # Type checking
```

#### JavaScript/React
- Follow **Airbnb JavaScript Style Guide**
- Use **ESLint** and **Prettier**
- Functional components preferred

```bash
# Format
prettier --write src/
eslint src/ --fix
```

#### Configuration Files
- Use **YAML** for configs (consistent indentation)
- Document all settings with comments

### Commit Messages

Follow **Conventional Commits** format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Type:** `feat`, `fix`, `docs`, `test`, `chore`, `refactor`, `perf`
**Scope:** `cie`, `adf`, `dashboard`, `awareness`, `auth`, `data-pipeline`, `infra`

**Examples:**
```
feat(cie): add transformer-based anomaly detector for network traffic

Implements a multi-head attention mechanism to detect behavioral anomalies
in network traffic with 94% accuracy on benchmark dataset.

Closes #42
```

```
fix(adf): resolve SOAR latency issue in incident response workflow

Optimized event queue processing and reduced database queries.
Response time decreased from 450ms to 120ms.

Closes #156
```

---

## 🧪 Testing Requirements

All contributions must include tests. We maintain >80% code coverage.

### Unit Tests
```bash
pytest tests/unit/ -v
pytest tests/unit/ --cov=src/  # With coverage report
```

### Integration Tests
```bash
pytest tests/integration/ -v
```

### Security Tests
```bash
pytest tests/security/ -v
bandit -r src/  # Security vulnerability scanning
```

### Test Structure
```python
# tests/unit/cie/test_anomaly_detector.py

import pytest
from src.cie.detectors import AnomalyDetector

class TestAnomalyDetector:
    @pytest.fixture
    def detector(self):
        return AnomalyDetector(model="lstm")
    
    def test_detects_network_anomalies(self, detector):
        # Arrange
        normal_traffic = [1, 2, 3, 4, 5]
        anomalous_traffic = [1, 100, 3, 4, 5]
        
        # Act
        normal_score = detector.score(normal_traffic)
        anomaly_score = detector.score(anomalous_traffic)
        
        # Assert
        assert normal_score < 0.5
        assert anomaly_score > 0.8
    
    def test_handles_empty_input(self, detector):
        with pytest.raises(ValueError):
            detector.score([])
```

---

## 📝 Documentation

### Docstring Format (Google Style)
```python
def detect_anomaly(traffic_data: List[float], threshold: float = 0.8) -> Dict[str, Any]:
    """Detect network traffic anomalies using LSTM model.
    
    Analyzes incoming traffic patterns and identifies deviations from
    established baselines using a trained LSTM neural network.
    
    Args:
        traffic_data: List of traffic volume measurements (floats).
        threshold: Anomaly confidence threshold (0-1). Default: 0.8.
    
    Returns:
        Dictionary containing:
            - is_anomaly (bool): Whether traffic is anomalous
            - confidence (float): Confidence score (0-1)
            - alert_level (str): 'low', 'medium', 'high'
            - explanation (str): Human-readable reason for detection
    
    Raises:
        ValueError: If traffic_data is empty or threshold is invalid.
        ModelNotLoadedError: If LSTM model is not initialized.
    
    Example:
        >>> detector = AnomalyDetector()
        >>> result = detector.detect_anomaly([1, 2, 3, 100, 5], 0.8)
        >>> print(result['alert_level'])
        'high'
    """
    # Implementation
```

### README Updates
When adding new modules or features, update relevant README files:
- `README.md` - High-level overview changes
- `docs/ARCHITECTURE.md` - System design updates
- `src/[component]/README.md` - Component-specific documentation

---

## 🔍 Pull Request Process

### Before Submitting

1. **Sync with upstream:**
   ```bash
   git fetch upstream
   git rebase upstream/main
   ```

2. **Run all tests:**
   ```bash
   pytest tests/ -v --cov=src/
   ```

3. **Check code quality:**
   ```bash
   black src/ && isort src/
   pylint src/
   mypy src/
   bandit -r src/
   ```

4. **Update documentation:**
   - Update relevant `.md` files
   - Update docstrings if API changed
   - Update changelog in `CHANGELOG.md`

### PR Title Format
Follow Conventional Commits for PR titles:
```
feat(cie): add gnn-based threat correlation engine
fix(dashboard): resolve memory leak in real-time updates
docs(api): add webhook authentication examples
```

### PR Description Template
```markdown
## Description
Brief description of changes.

## Type of Change
- [ ] New feature
- [ ] Bug fix
- [ ] Documentation
- [ ] Breaking change

## Related Issues
Closes #issue-number

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Security tests passed
- [ ] Manual testing completed

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Comments added for complex logic
- [ ] Documentation updated
- [ ] No new warnings generated
- [ ] Test coverage maintained (>80%)
```

### Review Process
- Minimum 2 approvals required (maintainers + domain expert)
- All CI/CD checks must pass
- No merge conflicts
- Code coverage must not decrease

---

## 🐛 Reporting Bugs

### Bug Report Template
```markdown
## Description
Clear description of the bug.

## Steps to Reproduce
1. Step one
2. Step two
3. See error

## Expected Behavior
What should happen

## Actual Behavior
What actually happens

## Screenshots/Logs
Include relevant logs or screenshots

## Environment
- OS: [e.g., Ubuntu 20.04]
- Python: [e.g., 3.9.5]
- Branch: [e.g., main]

## Additional Context
Any other relevant information
```

---

## 💡 Feature Requests

### Feature Request Template
```markdown
## Description
Clear description of the desired feature.

## Motivation
Why is this feature needed?

## Proposed Solution
Your suggested implementation (if any).

## Alternatives Considered
Other approaches you've thought about.

## Additional Context
Relevant references, research, or examples.
```

---

## 📚 Component-Specific Guidelines

### Cyber Intelligence Engine (CIE)
- Models must achieve minimum 90% accuracy on test sets
- Include model versioning and reproducibility notes
- Document data pipelines and preprocessing steps
- Performance benchmarks required

### Autonomous Defense Framework (ADF)
- Response time targets: <100ms for automated actions
- Test all failure modes and edge cases
- Include rollback procedures
- Document policy syntax clearly

### Dashboard
- Accessibility: WCAG 2.1 AA minimum
- Performance: <3s load time, <100ms interaction response
- Browser support: Chrome, Firefox, Safari, Edge (latest 2 versions)
- Mobile responsive

### Data Pipelines
- Error handling and retry logic required
- Data validation and quality checks
- Monitoring and alerting integration
- Documentation of schema and transformations

---

## 🚀 Performance & Security

### Performance Guidelines
- Database queries: <100ms on average
- API responses: <500ms p95
- Memory usage: Profile with `memory_profiler`
- CPU usage: Monitor with production profiling tools

### Security Guidelines
- No hardcoded credentials
- Sensitive data encrypted at rest and in transit
- Input validation on all APIs
- Security scanning: `bandit`, `safety`, `semgrep`
- OWASP Top 10 awareness

---

## 📊 Contribution Recognition

Contributors are recognized in:
- `CONTRIBUTORS.md` (after first merged PR)
- GitHub contributor graph
- Release notes (for significant contributions)
- Annual acknowledgment documentation

---

## 🆘 Getting Help

- **Questions?** Open a [Discussion](https://github.com/Tahidi100/SentinelAI-Ke/discussions)
- **Need guidance?** Ask in our [Discussions board](https://github.com/Tahidi100/SentinelAI-Ke/discussions)
- **Found an issue?** Open an [Issue](https://github.com/Tahidi100/SentinelAI-Ke/issues)
- **Want to chat?** Join our community Slack (link in README)

---

## 📜 License

By contributing, you agree that your contributions will be licensed under the same MIT License that covers this project.

---

**Thank you for making SentinelAI-Ke better! Your contributions help secure Kenya's digital future. 🇰🇪**