// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

/**
 * @title ResearchTrust
 * @dev A decentralized platform for managing and funding research projects
 * @author Research Trust Team
 */
contract ResearchTrust {
    
    // Structs
    struct ResearchProject {
        uint256 id;
        string title;
        string description;
        address researcher;
        uint256 fundingGoal;
        uint256 currentFunding;
        uint256 deadline;
        bool isActive;
        bool isCompleted;
        mapping(address => uint256) contributions;
        address[] contributors;
    }
    
    struct Milestone {
        uint256 projectId;
        string description;
        uint256 fundingAmount;
        bool isCompleted;
        bool isApproved;
        uint256 approvalCount;
        mapping(address => bool) approvals;
    }
    
    // State variables
    mapping(uint256 => ResearchProject) public projects;
    mapping(uint256 => Milestone[]) public projectMilestones;
    mapping(address => bool) public verifiedResearchers;
    mapping(address => uint256[]) public researcherProjects;
    
    uint256 public projectCounter;
    uint256 public totalFundsRaised;
    address public owner;
    uint256 public constant MIN_CONTRIBUTION = 0.01 ether;
    uint256 public constant PLATFORM_FEE_PERCENTAGE = 2; // 2%
    
    // Events
    event ProjectCreated(
        uint256 indexed projectId,
        string title,
        address indexed researcher,
        uint256 fundingGoal,
        uint256 deadline
    );
    
    event ProjectFunded(
        uint256 indexed projectId,
        address indexed contributor,
        uint256 amount
    );
    
    event MilestoneCompleted(
        uint256 indexed projectId,
        uint256 milestoneIndex,
        uint256 fundsReleased
    );
    
    event ResearcherVerified(address indexed researcher);
    
    // Modifiers
    modifier onlyOwner() {
        require(msg.sender == owner, "Only owner can call this function");
        _;
    }
    
    modifier onlyVerifiedResearcher() {
        require(verifiedResearchers[msg.sender], "Only verified researchers can call this function");
        _;
    }
    
    modifier projectExists(uint256 _projectId) {
        require(_projectId > 0 && _projectId <= projectCounter, "Project does not exist");
        _;
    }
    
    constructor() {
        owner = msg.sender;
        projectCounter = 0;
    }
    
    /**
     * @dev Core Function 1: Create a new research project
     * @param _title Project title
     * @param _description Project description
     * @param _fundingGoal Amount of funding needed in wei
     * @param _durationDays Project duration in days
     */
    function createProject(
        string memory _title,
        string memory _description,
        uint256 _fundingGoal,
        uint256 _durationDays
    ) external onlyVerifiedResearcher {
        require(bytes(_title).length > 0, "Title cannot be empty");
        require(bytes(_description).length > 0, "Description cannot be empty");
        require(_fundingGoal > 0, "Funding goal must be greater than 0");
        require(_durationDays > 0, "Duration must be greater than 0");
        
        projectCounter++;
        uint256 deadline = block.timestamp + (_durationDays * 1 days);
        
        ResearchProject storage newProject = projects[projectCounter];
        newProject.id = projectCounter;
        newProject.title = _title;
        newProject.description = _description;
        newProject.researcher = msg.sender;
        newProject.fundingGoal = _fundingGoal;
        newProject.currentFunding = 0;
        newProject.deadline = deadline;
        newProject.isActive = true;
        newProject.isCompleted = false;
        
        researcherProjects[msg.sender].push(projectCounter);
        
        emit ProjectCreated(
            projectCounter,
            _title,
            msg.sender,
            _fundingGoal,
            deadline
        );
    }
    
    /**
     * @dev Core Function 2: Fund a research project
     * @param _projectId ID of the project to fund
     */
    function fundProject(uint256 _projectId) external payable projectExists(_projectId) {
        require(msg.value >= MIN_CONTRIBUTION, "Minimum contribution not met");
        
        ResearchProject storage project = projects[_projectId];
        require(project.isActive, "Project is not active");
        require(block.timestamp <= project.deadline, "Project deadline has passed");
        require(!project.isCompleted, "Project is already completed");
        
        // Calculate platform fee
        uint256 platformFee = (msg.value * PLATFORM_FEE_PERCENTAGE) / 100;
        uint256 contributionAmount = msg.value - platformFee;
        
        // Update project funding
        project.currentFunding += contributionAmount;
        
        // Track contributor
        if (project.contributions[msg.sender] == 0) {
            project.contributors.push(msg.sender);
        }
        project.contributions[msg.sender] += contributionAmount;
        
        totalFundsRaised += contributionAmount;
        
        // Send platform fee to owner
        payable(owner).transfer(platformFee);
        
        emit ProjectFunded(_projectId, msg.sender, contributionAmount);
        
        // Check if funding goal is reached
        if (project.currentFunding >= project.fundingGoal) {
            project.isActive = false;
        }
    }
    
    /**
     * @dev Core Function 3: Release milestone funding with community approval
     * @param _projectId ID of the project
     * @param _milestoneIndex Index of the milestone to approve
     */
    function approveMilestone(uint256 _projectId, uint256 _milestoneIndex) 
        external 
        projectExists(_projectId) 
    {
        ResearchProject storage project = projects[_projectId];
        require(project.contributions[msg.sender] > 0, "Only contributors can approve milestones");
        require(_milestoneIndex < projectMilestones[_projectId].length, "Invalid milestone index");
        
        Milestone storage milestone = projectMilestones[_projectId][_milestoneIndex];
        require(milestone.isCompleted, "Milestone not marked as completed");
        require(!milestone.isApproved, "Milestone already approved");
        require(!milestone.approvals[msg.sender], "You have already approved this milestone");
        
        milestone.approvals[msg.sender] = true;
        milestone.approvalCount++;
        
        // Check if majority of contributors approved (simple majority)
        uint256 totalContributors = project.contributors.length;
        if (milestone.approvalCount > totalContributors / 2) {
            milestone.isApproved = true;
            
            // Release funds to researcher
            uint256 releaseAmount = milestone.fundingAmount;
            if (releaseAmount <= address(this).balance) {
                payable(project.researcher).transfer(releaseAmount);
                emit MilestoneCompleted(_projectId, _milestoneIndex, releaseAmount);
            }
        }
    }
    
    // Additional utility functions
    
    /**
     * @dev Verify a researcher (only owner)
     */
    function verifyResearcher(address _researcher) external onlyOwner {
        verifiedResearchers[_researcher] = true;
        emit ResearcherVerified(_researcher);
    }
    
    /**
     * @dev Add milestone to a project
     */
    function addMilestone(
        uint256 _projectId,
        string memory _description,
        uint256 _fundingAmount
    ) external projectExists(_projectId) {
        require(projects[_projectId].researcher == msg.sender, "Only project researcher can add milestones");
        
        Milestone storage newMilestone = projectMilestones[_projectId].push();
        newMilestone.projectId = _projectId;
        newMilestone.description = _description;
        newMilestone.fundingAmount = _fundingAmount;
        newMilestone.isCompleted = false;
        newMilestone.isApproved = false;
        newMilestone.approvalCount = 0;
    }
    
    /**
     * @dev Mark milestone as completed
     */
    function completeMilestone(uint256 _projectId, uint256 _milestoneIndex) 
        external 
        projectExists(_projectId) 
    {
        require(projects[_projectId].researcher == msg.sender, "Only project researcher can complete milestones");
        require(_milestoneIndex < projectMilestones[_projectId].length, "Invalid milestone index");
        
        projectMilestones[_projectId][_milestoneIndex].isCompleted = true;
    }
    
    /**
     * @dev Get project details
     */
    function getProject(uint256 _projectId) 
        external 
        view 
        projectExists(_projectId) 
        returns (
            uint256 id,
            string memory title,
            string memory description,
            address researcher,
            uint256 fundingGoal,
            uint256 currentFunding,
            uint256 deadline,
            bool isActive,
            bool isCompleted
        ) 
    {
        ResearchProject storage project = projects[_projectId];
        return (
            project.id,
            project.title,
            project.description,
            project.researcher,
            project.fundingGoal,
            project.currentFunding,
            project.deadline,
            project.isActive,
            project.isCompleted
        );
    }
    
    /**
     * @dev Get contributor's contribution to a project
     */
    function getContribution(uint256 _projectId, address _contributor) 
        external 
        view 
        projectExists(_projectId) 
        returns (uint256) 
    {
        return projects[_projectId].contributions[_contributor];
    }
    
    /**
     * @dev Get all projects by a researcher
     */
    function getResearcherProjects(address _researcher) 
        external 
        view 
        returns (uint256[] memory) 
    {
        return researcherProjects[_researcher];
    }
    
    /**
     * @dev Emergency withdrawal (only owner)
     */
    function emergencyWithdraw() external onlyOwner {
        payable(owner).transfer(address(this).balance);
    }
    
    // Fallback function
    receive() external payable {
        revert("Direct payments not accepted");
    }
}
