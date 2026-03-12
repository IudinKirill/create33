<script>

    export default{
        data(){
            return {
                name2: '',
                disabled: false
            }
        },
        props: ['category', 'index', 'from'],
        methods:{
            Editing(){
                this.disabled = !this.disabled;          
            },
            deleteCategory(id){
                this.$emit('deleteCategory', id)
            },
             updateCategory(id){
                
            if (!this.name2.trim()) {
                console.log('Введите название категории');
                return
            }
            this.$emit('updateCategory', id, this.name2 );
            this.name2 = '';
            }
        }
        
    }
</script>



<template>
    <div>
        <li>
        <span>{{ from*1 + index }}</span>
        <p>{{ category.name }}</p>
        <button @click="deleteCategory(category.id)">Delete</button>
        <button @click="Editing()">Edit</button>
        </li>
        <ul v-if="disabled">
            <input type="text" v-model="name2" placeholder="Name"/>
            <button @click="updateCategory(category.id)">Update</button>
        </ul> 
    </div>
    
</template>



<style scoped>
    button{
        padding: 6px 12px;
        border: 1px solid red;
        background-color: red;
        border-radius: 4px;
        color: white;
        font-size: 16px;
        transition: 400ms;
        cursor:pointer;
    }
    button:hover{
        color:red;
        background-color: white;
    }
    div{
        grid-template-rows: auto auto;
        padding: 6px 1vw;
        display:grid;
    }
    p{
    overflow-wrap: break-word;
    word-break: break-word;
    }
    li{
        display: grid;
        grid-template-columns: auto 1fr auto auto;
        align-items: center;
        column-gap: 2vw;
        padding: 6px 1vw;
        display:grid;
    }
    ul{
        display: flex;

    }
</style>
