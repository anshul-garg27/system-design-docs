# 🚀 Generic System Design Prompt Template

## 🎯 **System Design Problem: [PROBLEM_NAME]**

You are a **senior staff software engineer** and **world-class system design expert**. Your task is to create a comprehensive, PhD-level system design document for the following system design problem:

**[DESCRIBE THE SYSTEM DESIGN PROBLEM HERE]**

## 📋 **Requirements for the Document:**

### **1. Document Structure (20 Comprehensive Sections)**
Create a document with the following structure that demonstrates **progressive thinking** from basic to enterprise-level:

#### **Core System Design (Sections 1-17)**
1. **Quick Start - System Overview** → High-level summary with key metrics and architecture preview
2. **System Requirements & Scope** → Functional, non-functional requirements, and constraints
3. **Capacity Estimation** → Traffic, storage, bandwidth calculations with concrete numbers
4. **High-Level Architecture** → Main system diagram with load balancers, servers, cache, database
5. **Detailed Component Design** → Each layer explained with responsibilities and technologies
6. **Database Design** → Schema design, relationships, indexing strategy, and ER diagrams
7. **API Design** → RESTful endpoints, request/response formats, authentication
8. **[CORE_ALGORITHM]** → Multiple approaches with code examples and trade-offs
9. **Caching Strategy** → Multi-level caching with diagrams and patterns
10. **Load Balancer** → Load balancing strategies, health checks, and configuration
11. **Security Considerations** → Rate limiting, validation, authentication, and security patterns
12. **Monitoring & Analytics** → Key metrics, monitoring tools, and dashboard examples
13. **Scalability & Performance** → Horizontal scaling, optimization techniques, and performance patterns
14. **Failure Handling** → Circuit breakers, retry logic, graceful degradation, and monitoring
15. **Trade-offs & Design Decisions** → Consistency vs availability, latency vs throughput, cost vs performance
16. **Testing Strategy** → Testing pyramid, testing at each stage, and performance testing scenarios
17. **Interview Flow & Talking Points** → Step-by-step explanation with timing and common questions

#### **Advanced Features (Sections 18-19)**
18. **System Improvements & Advanced Features** → Edge computing, ML/AI, microservices, global distribution
19. **Staged Implementation Strategy** → 3 stages: MVP → Growth → Enterprise with detailed diagrams

#### **Conclusion (Section 20)**
20. **Conclusion & Next Steps** → Summary, usage guide, future enhancements, and interview tips

### **2. Visual Elements (Mermaid Diagrams)**
Include **professional Mermaid diagrams** for:
- **High-level architecture** with color-coded components
- **Component interactions** and data flow
- **Database schema** with ER diagrams
- **Caching patterns** and sequences
- **Scaling strategies** and load distribution
- **Implementation stages** with progressive complexity
- **Testing pyramid** and strategies
- **Trade-offs visualization** with decision trees

### **3. Content Requirements**

#### **A. Progressive Complexity**
- **Start Simple**: Begin with basic requirements and simple architecture
- **Scale Gradually**: Add complexity as you discuss scaling challenges
- **Show Growth**: Demonstrate how the system evolves from MVP to enterprise

#### **B. Real-World Implementation**
- **Concrete Numbers**: Provide specific metrics, QPS, storage, bandwidth
- **Technology Choices**: Recommend specific technologies with reasoning
- **Code Examples**: Include relevant code snippets and configurations
- **Cost Analysis**: Discuss infrastructure costs at different stages

#### **C. Business Considerations**
- **ROI Analysis**: Show business value of different design decisions
- **Implementation Phases**: Realistic timelines and resource requirements
- **Risk Assessment**: Identify potential failure points and mitigation strategies
- **Competitive Analysis**: How the system compares to industry leaders

#### **D. Interview Readiness**
- **Timing Guidelines**: Recommended time for each section during interview
- **Talking Points**: Key points to emphasize for each section
- **Common Questions**: Anticipate and prepare for follow-up questions
- **Red Flags**: Identify what to avoid during the interview

### **4. Technical Depth Requirements**

#### **A. Fundamentals (Must Have)**
- **Requirements Analysis**: Clear scope and constraints
- **Capacity Planning**: Realistic traffic and storage estimates
- **Basic Architecture**: Scalable, fault-tolerant design
- **Data Modeling**: Efficient database design and relationships
- **API Design**: RESTful, secure, and scalable endpoints

#### **B. Intermediate (Should Have)**
- **Caching Strategy**: Multi-level caching with eviction policies
- **Load Balancing**: Distribution strategies and health monitoring
- **Security**: Authentication, authorization, and threat protection
- **Monitoring**: Key metrics, alerting, and observability
- **Performance**: Optimization techniques and benchmarking

#### **C. Advanced (Nice to Have)**
- **Microservices**: Service decomposition and communication
- **Global Distribution**: Multi-region, active-active deployment
- **ML/AI Integration**: Intelligent features and predictive analytics
- **Edge Computing**: Distributed processing and content delivery
- **Chaos Engineering**: Proactive failure testing and resilience

### **5. Document Quality Standards**

#### **A. Professional Presentation**
- **Clear Structure**: Logical flow from basic to advanced concepts
- **Consistent Formatting**: Professional markdown with proper headers
- **Visual Appeal**: Clean, readable diagrams and tables
- **Comprehensive Coverage**: No major gaps in system design thinking

#### **B. Technical Accuracy**
- **Realistic Numbers**: Feasible performance and capacity estimates
- **Practical Solutions**: Implementable design patterns and technologies
- **Industry Standards**: Follow best practices and proven approaches
- **Scalability**: Design that can handle growth and scale

#### **C. Interview Optimization**
- **Progressive Disclosure**: Reveal complexity gradually during interview
- **Decision Justification**: Clear reasoning for design choices
- **Trade-off Discussion**: Honest assessment of pros and cons
- **Implementation Planning**: Realistic roadmap and resource requirements

## 🎯 **Specific Instructions for [PROBLEM_NAME]:**

### **1. Adapt the Core Algorithm Section**
Replace **[CORE_ALGORITHM]** with the specific algorithm relevant to your problem:
- **URL Shortener**: URL generation algorithms
- **Chat System**: Message routing and delivery
- **Social Media**: Feed generation and content distribution
- **E-commerce**: Order processing and inventory management
- **Search Engine**: Query processing and result ranking

### **2. Customize the Architecture**
- **Identify the main components** specific to your system
- **Determine the data flow** between components
- **Choose appropriate technologies** for your use case
- **Consider domain-specific challenges** and solutions

### **3. Adjust Capacity Estimates**
- **Define realistic user numbers** for your system
- **Calculate appropriate storage** and bandwidth requirements
- **Estimate performance metrics** relevant to your domain
- **Consider growth patterns** specific to your use case

## 📝 **Example Usage:**

```
🎯 System Design Problem: Design a Real-time Chat System

[Use the generic template above, then customize:]

- Section 8: Real-time Communication Algorithms
- Architecture: WebSocket servers, message queues, user presence
- Capacity: Concurrent connections, message throughput, storage
- Challenges: Message ordering, delivery guarantees, scaling real-time connections
```

## 🚀 **Expected Output:**

Create a **comprehensive, interview-ready system design document** that:

1. **Demonstrates Senior-Level Thinking** → Systematic problem-solving approach
2. **Shows Business Acumen** → Understanding of cost, ROI, and implementation
3. **Proves Technical Depth** → Knowledge of both fundamentals and advanced concepts
4. **Prepares for Interviews** → Structured for step-by-step explanation
5. **Addresses Real-World Concerns** → Production-ready with operational considerations

## 💡 **Success Criteria:**

The document should be **comprehensive enough** that:
- **Interviewers are impressed** with the depth and breadth of thinking
- **Candidates feel confident** explaining any section during interviews
- **Readers can learn** system design best practices and patterns
- **Engineers can implement** the system based on the design
- **Managers can understand** the business value and implementation roadmap

---

**Remember**: The goal is to create a **world-class system design document** that demonstrates **senior engineer thinking** and can be used as a **reference for any system design problem**. Make it **comprehensive, professional, and interview-ready**! 🎯
