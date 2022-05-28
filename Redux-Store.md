`session: {
	user: {
		first_name,
		last_name,
		occupation,
		bio,
		email,
}
}

users?

projects: {
	byId: {
		projectId1: {
			name,
			description,
			start_date,
			end_date,
			is_archived,
			is_private,
			priority,
			owner,
			status,
			tasks = [taskId1, taskId2, taskId3,…],
			members = [userId1, userId2, userId3,...]
}
},
allIds: [projectId1, projectId2, projectId3, projectId4, …]
}

tasks: {
	byId: {
	taskId1: {
		name,
		description,
		create_date,
		end_date,
		is_completed,
		status,
		priority,
		assigner,
		assignee,
		project,
		comments = []
} ….
},
	allIds: [taskId1, taskId2, taskId3, …]
}

teammates: {
}
`