
<script>
  import FeedbackForm from '$lib/components/FeedbackForm.svelte';
  import FeedbackList from '$lib/components/FeedbackList.svelte';
  import FeedbackStats from '$lib/components/FeedbackStats.svelte';


    let feedback =[

    {
        id:1,
        rating:10,
        text : 'Lorem ipsum dolor sit amet consectetur adipisicing elit. Pariatur veniam deserunt aliquam repellat. Iste debitis enim, quam repudiandae sunt, odit labore nostrum sed quis molestiae fugit cum consectetur inventore sint.'
    },
    {
        id:2,
        rating:9,
        text : 'Lorem ipsum dolor sit amet consectetur adipisicing elit. Pariatur veniam deserunt aliquam repellat. Iste debitis enim, quam repudiandae sunt, odit labore nostrum sed quis molestiae fugit cum consectetur inventore sint.'
    },
    {
        id:3,
        rating:8,
        text : 'Lorem ipsum dolor sit amet consectetur adipisicing elit. Pariatur veniam deserunt aliquam repellat. Iste debitis enim, quam repudiandae sunt, odit labore nostrum sed quis molestiae fugit cum consectetur inventore sint.'
    }
    ]

    $:count =feedback.length

    $:average = count === 0 ? 0 : feedback.reduce((a,{rating})=> a+rating,0)/count

    const addFeedback = (e) => {
        feedback = [e.detail, ...feedback]
    }

    const deleteFeedback =(e)=>{
        const itemId = e.detail
        feedback = feedback.filter((item)=>item.id!=itemId)
    }
</script>

<main>
    <FeedbackForm on:add-feedback={addFeedback}/>
    <FeedbackStats {count} {average}/>
<FeedbackList {feedback} on:delete-feedback={deleteFeedback}/>

</main>