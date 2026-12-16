@and(less(item()?['start'], utcNow()), or(contains(toLower(item()?['subject']), 'demo'), contains(toLower(item()?['subject']), 'walkthrough'), contains(toLower(item()?['subject']), 'review')))


@and(greaterOrEquals(item()?['start'], utcNow()), contains(toLower(item()?['subject']), 'demo'))



