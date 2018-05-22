<template>
    <div class="container">
        <div class="btn-area">
            <XButton v-for="(item, index) in avilableMoney" class="btnSpace" :key="index+1" :isPrimary="currentIndex == index" :obj="{'key':index,'value':item}"  @clickThis="myClick">{{item}}</XButton>
        </div>
    </div>
</template>
<script>

  import HdInput from '../components/Input/index.vue';
  import XButton from '../components/ButtonX/index.vue';

  export default {
    name: 'UserLogin',
    data() {
      return {
        active: '1',
        avilableMoney: ['10000,00', '2000', '3000', '3000', '3000', '3000', '3000', '3000', '3000', '3000'],
        currentIndex: 0
      };
    },
    components: { HdInput, XButton },
    methods: {
        myClick(obj){
            this.currentIndex = obj.key;
            console.log(obj);
        },
        changeActive( value){
            console.log(value);
            this.active = value;
        },
       shareitkeyPress(e){
           console.log('shareitkeyPress');
           console.log(e.target.value);
       },
       shareitKeydown(e){
           console.log('shareitKeydown');
           console.log(e.target.value);
       },
       shareitkeyUp(e){
           console.log('shareitkeyUp');
           console.log(e.target.value);
       },
        shareitblur(e) {
         console.log('shareitblur');
        },
        shareitfocuse(){
           console.log('shareitfocuse'); 
        },
        shareitinput(){
            console.log('shareitinput'); 
        },
        shareitchange(){
            console.log('shareitchange'); 
        }
    },
  };
</script>
<style lang="scss" scoped>
  @import "../scss/utils/func";
    .btn-area{
        display: flex;
        flex-wrap: wrap;
        flex-direction: row;
        .btnSpace {
            margin-right: r(10);
            margin-top: r(5);
        }
    }
</style>
