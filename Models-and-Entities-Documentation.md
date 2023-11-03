<details>
<summary>Podcast</summary>

| Attribute      | Type    | Relationship      | Optional | Unique | Description                      |
|----------------|---------|-------------------|----------|--------|----------------------------------|
| id             | `int`   |                   | ❌        | ✅      | Unique identifier for the podcast|
| coverArt       | `string`|                   | ✅        | ❌      | Cover art for the podcast        |
| podcasterId    | `int`   | 1:1 with User     | ❌        | ❌      | ID of the podcaster              |
| tags           | `string[]`|                 | ✅        | ❌      | Tags related to the podcast      |
| description    | `string`|                   | ✅        | ❌      | Description of the podcast       |
| isExplicit     | `boolean`|                  | ❌        | ❌      | Whether the podcast is explicit  |
| type           | `string`|                   | ✅        | ❌      | Type or genre of the podcast     |
| creationDate   | `datetime`|                 | ❌        | ❌      | Date the podcast was created     |
| episodes       | `Episode[]`| M:1            | ✅        | ❌      | List of episodes in the podcast  |
| averageRating  | `float` |                   | ✅        | ❌      | Average rating of the podcast    |
| monthlyListeners| `int`   |                  | ✅        | ❌      | Number of monthly listeners      |

</details>

<details>
<summary>Episode</summary>

| Attribute      | Type    | Relationship      | Optional | Unique | Description                      |
|----------------|---------|-------------------|----------|--------|----------------------------------|
| id             | `int`   |                   | ❌        | ✅      | Unique identifier for the episode|
| podcastId      | `int`   | M:1 with Podcast  | ❌        | ❌      | ID of the podcast                |
| episodeName    | `string`|                   | ✅        | ❌      | Name of the episode              |
| thumbnail       | `string`|                   | ✅        | ❌      | Thumbnail for the episode        |
| description    | `string`|                   | ✅        | ❌      | Description of the episode        |
| duration       | `int`   |                   | ✅        | ❌      | Duration of the episode in seconds|
| releaseDate    | `datetime`|                 | ✅        | ❌      | Release date of the episode      |
| isExplicit     | `boolean`|                  | ❌        | ❌      | Whether the episode is explicit  |
| playCount      | `int`   |                   | ✅        | ❌      | Number of times episode was played|
| likes          | `Like[]`| M:1              | ✅        | ❌      | List of likes for the episode    |
| comments       | `Comment[]`| M:1            | ✅        | ❌      | List of comments for the episode |
| bookmarks      | `Bookmark[]`| M:1           | ✅        | ❌      | List of bookmarks for the episode|
| sections       | `Section[]`| M:1            | ✅        | ❌      | List of sections in the episode  |
| annotations    | `Annotation[]`| M:M         | ✅        | ❌      | List of annotations for the episode|
| sponsors       | `Sponsor[]`| M:M            | ✅        | ❌      | List of sponsors for the episode |
| transcripts    | `TranscriptLine[]`| 1:M      | ✅        | ❌      | List of transcripts for the episode|

</details>

<details>
<summary>Annotation</summary>

| Attribute      | Type    | Relationship      | Optional | Unique | Description                      |
|----------------|---------|-------------------|----------|--------|----------------------------------|
| timestamp      | `int`   |                   | ❌        | ❌      | Timestamp of the annotation      |
| duration       | `int`   |                   | ✅        | ❌      | Duration of the annotation       |
| content        | `string`|                   | ❌        | ❌      | Content of the annotation        |
| type           | `string`|                   | ❌        | ❌      | Type of the annotation           |
| sponsorship    | `int`   | 1:1 with Sponsor  | ✅        | ❌      | Sponsorship for the annotation   |
| mediaLink      | `int`   | 1:1 with MediaLink| ✅        | ❌      | Media link for the annotation    |

</details>

<details>
<summary>Bookmark</summary>

| Attribute      | Type    | Relationship      | Optional | Unique | Description                      |
|----------------|---------|-------------------|----------|--------|----------------------------------|
| id             | `int`   |                   | ✅        | ✅      | Unique identifier for the bookmark|
| episodeId | `int`   | M:1 with Episode  | ❌        | ❌      | ID of the episode the bookmark is part of|
| title          | `string`|                   | ✅        | ❌      | Title of the bookmark           |
| note           | `string`|                   | ✅        | ❌      | Note for the bookmark           |
| timestamp      | `int`   |                   | ✅        | ❌      | Timestamp of the bookmark       |

</details>

<details>
<summary>Section</summary>

| Attribute      | Type    | Relationship      | Optional | Unique | Description                      |
|----------------|---------|-------------------|----------|--------|----------------------------------|
| id             | `int`   |                   | ❌        | ✅      | Unique identifier for the section|
| episodeId      | `int`   | M:1 with Episode  | ❌        | ❌      | ID of the episode the section is part of|
| title          | `string`|                   | ✅        | ❌      | Title of the section             |
| timestamp      | `int`   |                   | ✅        | ❌      | Timestamp of the section         |

</details>

<details>
<summary>User</summary>

| Attribute      | Type    | Relationship      | Optional | Unique | Description                      |
|----------------|---------|-------------------|----------|--------|----------------------------------|
| id             | `int`   |                   | ❌       | ✅      | Unique identifier for the user   |
| username       | `string`|                   | ❌        | ✅      | Username of the user             |
| email          | `string`|                   | ❌        | ✅      | Email of the user                |
| password       | `string`|                   | ❌        | ❌      | Password of the user             |
| avatar         | `string`|                   | ✅        | ❌      | Avatar of the user               |
| interests      | `string[]`|                 | ✅        | ❌      | Interests of the user            |
| dateOfBirth    | `datetime`|                 | ✅        | ❌      | Date of birth of the user        |
| gender         | `string`|                   | ✅        | ❌      | Gender of the user               |
| isPodcaster    | `boolean`|                  | ❌        | ❌      | Whether the user is a podcaster  |
| podcasts       | `Podcast[]`| M:1            | ✅        | ❌      | List of podcasts by the user     |

</details>

<details>
<summary>PodcastFollow</summary>

| Attribute      | Type    | Relationship      | Optional | Unique | Description                      |
|----------------|---------|-------------------|----------|--------|----------------------------------|
| userId         | `int`   | M:1 with User     | ❌        | ❌      | ID of the user following         |
| podcastId      | `int`   | M:1 with Podcast  | ❌        | ❌      | ID of the podcast being followed |

</details>

<details>
<summary>Subscription</summary>

| Attribute      | Type    | Relationship      | Optional | Unique | Description                      |
|----------------|---------|-------------------|----------|--------|----------------------------------|
| userId         | `int`   | M:1 with User     | ❌        | ❌      | ID of the user subscribing       |
| type           | `string`|                   | ❌        | ❌      | Type of subscription             |
| startDate      | `datetime`|                 | ✅        | ❌      | Start date of the subscription   |
| endDate        | `datetime`|                 | ✅        | ❌      | End date of the subscription      |

</details>

<details>
<summary>PodcastRating</summary>

| Attribute      | Type    | Relationship      | Optional | Unique | Description                      |
|----------------|---------|-------------------|----------|--------|----------------------------------|
| id             | `int`   |                   | ❌        | ✅      | Unique identifier for the rating |
| podcastId      | `int`   | M:1 with Podcast  | ❌        | ❌      | ID of the podcast being rated    |
| rating         | `float` |                   | ✅        | ❌      | Rating given to the podcast      |

</details>

<details>
<summary>Sponsor</summary>

| Attribute      | Type    | Relationship      | Optional | Unique | Description                      |
|----------------|---------|-------------------|----------|--------|----------------------------------|
| id             | `int`   |                   | ❌        | ✅      | Unique identifier for the sponsor|
| name           | `string`|                   | ✅        | ❌      | Name of the sponsor              |
| website        | `string`|                   | ✅        | ❌      | Website of the sponsor           |

</details>

<details>
<summary>MediaLink</summary>

| Attribute      | Type    | Relationship      | Optional | Unique | Description                      |
|----------------|---------|-------------------|----------|--------|----------------------------------|
| platform       | `string`|                   | ✅        | ❌      | Platform of the media link       |
| url            | `string`|                   | ✅        | ❌      | URL of the media link            |

</details>

<details>
<summary>TranscriptLine</summary>

| Attribute      | Type    | Relationship      | Optional | Unique | Description                      |
|----------------|---------|-------------------|----------|--------|----------------------------------|
| timestamp      | `int`   |                   | ✅        | ❌      | Timestamp of the transcript line |
| text           | `string`|                   | ✅        | ❌      | Text of the transcript line      |
| speaker        | `string`|                   | ✅        | ❌      | Speaker of the transcript line   |

</details>

<details>
<summary>UserEpisodeInteraction</summary>

| Attribute            | Type       | Relationship      | Optional | Unique | Description                           |
|----------------------|------------|-------------------|----------|--------|---------------------------------------|
| id                   | `int`      |                   | ❌        | ✅      | Unique identifier for the interaction|
| userId               | `int`      | M:1 with User     | ❌        | ❌      | ID of the user                        |
| episodeId            | `int`      | M:1 with Episode  | ❌        | ❌      | ID of the episode                     |
| hasListened          | `boolean`  |                   | ✅        | ❌      | Whether the user has listened         |
| lastListenedPosition | `int`      |                   | ✅        | ❌      | Last listened position in seconds     |
| dateListened         | `datetime` |                   | ✅        | ❌      | Date when the user listened           |

</details>


<details>
<summary>Comment</summary>

| Attribute      | Type    | Relationship      | Optional | Unique | Description                      |
|----------------|---------|-------------------|----------|--------|----------------------------------|
| id             | `int`   |                   | ❌        | ✅      | Unique identifier for the comment|
| userId         | `int`   | M:1 with User     | ❌        | ❌      | ID of the user who made the comment|
| episodeId      | `int`   | M:1 with Episode  | ❌        | ❌      | ID of the episode the comment is for|
| text           | `string`|                   | ❌        | ❌      | Text of the comment              |
| dateCreated    | `datetime`|                 | ❌        | ❌      | Date the comment was created    |
| likes          | `Like[]`| M:1              | ✅        | ❌      | List of likes for the comment    |

</details>

<details>
<summary>Like</summary>

| Attribute      | Type    | Relationship      | Optional | Unique | Description                      |
|----------------|---------|-------------------|----------|--------|----------------------------------|
| userId         | `int`   | M:1 with User     | ❌        | ❌      | ID of the user who made the like |
| commentId      | `int`   | M:1 with Comment  | ✅        | ❌      | ID of the comment being liked    |
| episodeId      | `int`   | M:1 with Episode  | ✅        | ❌      | ID of the episode being liked    |

</details>

