    session: {
        user: {
            bio,
            email,
            first_name,
            id,
            last_name,
            occupation
        }
    },
    projects: {
        joinedProjects: {
            projectId1: {
                description,
                start_date,
                end_date,
                is_archived,
                is_private,
                members: [userId1, userId4]
                name,
                owner_id,
                priority,
                status,
                tasks: {}
            }
        }
        ownedProjects: {
            projectId2: {
                description,
                start_date,
                end_date,
                is_archived,
                is_private,
                members: [userId2, userId3]
                name,
                owner_id,
                priority,
                status,
                tasks: {}
            }       
        }
        projects: [{projectId1: {...project}}, {projectId2: {...project}}, {projectId3: {...project}}]
    }
    tasks: {
        assignedTasks: {
            taskId1: {
                name,
                description
            }, ...
        },
    },
    teammates: {
        allUsers: [
            userId1: {
                bio,
                email,
                first_name,
                id,
                last_name,
                occupation
            }, ...
        ],
        teammates: [userId1, userId3]
    },
    profiles: {}
}
```