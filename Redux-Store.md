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
    expenses: {
        byId: {
            expenseId1: {
                id,
                payer_id,
                bill_id,
                initial_charge,
                amount_due,
                settled,
                transaction_records = [transactionId1, transactionId2, ...]
            }, ...
        },
        allIds: [expenseId1, expenseId2, ...]
    },
    comments: {
        commentId1: {
            id,
            user_id,
            bill_id,
            message
        }, ...
    },
    transaction_records: {
        byId: {
            transaction_recordId1: {
                id,
                payer_id,
                recipient_id,
                expense_id,
                amount_paid
            }, ...
        },
        allIds: [transaction_recordId1, transaction_recordId2, ...]
    }
}```