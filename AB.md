<template>
    <div class="container">
        <div class="btn-area">
            <XButton v-for="(item, index) in avilableMoney" class="btnSpace" :key="index+1" :isPrimary="currentIndex == index" :obj="{'key':index,'value':item}"  @clickThis="myClick">{{item}}</XButton>
        </div>
        <div class="time-line-list">
            <div class="time-line-item">
                <p class="content">我是内容</p>
            </div>
            <div class="time-line-item">
                <p class="content">我是内容</p>
            </div>
            <div class="time-line-item">
                <p class="content">我是内容</p>
            </div>
            <div class="time-line-item">
                <p class="content">我是内容</p>
            </div>
            <div class="time-line-item">
                <p class="content">我是内容</p>
            </div>
            <div class="time-line-item">
                <p class="content">我是内容</p>
            </div>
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
    .time-line-list {
        .time-line-item {
            padding-left: 30px;
            .content {
                position: relative;
                padding-left: 15px;
                font-size: 16px;
                color: blue;
                &:before {
                    content: "•";
                    background-color: transparent;
                    color: blue;
                    font-weight: bold;
                    position: absolute;
                    left: 0;
                    font-size: r(40);
                    top: -20px;
                }
                &:after {
                   content: " ";
                   display: block;
                   width: 1px;
                   height: 15px;
                   border-left: 1px solid blue;
                   position: absolute;
                   top: 15px;
                   left: 7px;
                }
            }
            &:last-child {
                    .content:after{
                        visibility: hidden;
                        content: "";
                    }
                }
        }
    }
</style>



//index Xbutton
<template>
  <div>
    <button class="hd-btn" :class="classObj" href="javascript:;" @click="clickHandle()">
      <slot v-if="!isLoading"></slot>
    </button>
  </div>
</template>
<script>


  export default {
    props: ['isPrimary', 'isDisabled', 'isBordered', 'isLoading', 'obj'],
    computed: {
      classObj() {
        return {
          'hd-btn--primary': this.isPrimary,
          disabled: this.isDisabled,
          bordered: this.isBordered,
          loading: this.isLoading,
        };
      },
    },
    methods: {
      clickHandle() {
        if (this.isDisabled || this.isLoading) {
          return;
        }
        this.$emit('clickThis', this.obj);
      },
    },
  };
</script>

<style lang="scss" scoped>
@import "../../scss/utils/func";
.hd-btn {
  width: 100%;
  border-width: 0;
  outline: 0;
  -webkit-appearance: none;
  position: relative;
  display: block;
  margin-left: auto;
  margin-right: auto;
  padding-left: r(8);
  padding-right: r(8);
  box-sizing: border-box;
  font-size: r(9);
  text-align: center;
  text-decoration: none;
  color: #fff;
  line-height: 2.55555556;
  border-radius: r(5);
  -webkit-tap-highlight-color: rgba(0,0,0,0);
  overflow: hidden;
  &.hd-btn--primary {
    background-color: #F7941E;
    &.is-active, &:active {
      color: rgba(255, 255, 255, 0.6);
    }
  }
  &.disabled {
    background-color: #ddd;
    &.bordered {
      background-color: transparent;
      border: 1px solid #ddd;
      color: #ddd;
    }
  }
  &.bordered {
    background-color: transparent;
    border: 1px solid #F7941E;
    color: #F7941E;
  }
  &.loading {
    text-align: center;
    height: r(50);
    line-height: r(50);
    font-size: 14px;
    color: #666;
    &:before{
      content: " ";
      width: r(30);
      height: r(30);
      display: inline-block;
      vertical-align: middle;
      animation: scrollLoading 1s steps(12, end) infinite;
      background: transparent url(data:image/svg+xml;base64,PHN2ZyBjbGFzcz0iciIgd2lkdGg9JzEyMHB4JyBoZWlnaHQ9JzEyMHB4JyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxMDAgMTAwIj4KICAgIDxyZWN0IHg9IjAiIHk9IjAiIHdpZHRoPSIxMDAiIGhlaWdodD0iMTAwIiBmaWxsPSJub25lIiBjbGFzcz0iYmsiPjwvcmVjdD4KICAgIDxyZWN0IHg9JzQ2LjUnIHk9JzQwJyB3aWR0aD0nNycgaGVpZ2h0PScyMCcgcng9JzUnIHJ5PSc1JyBmaWxsPScjRTlFOUU5JwogICAgICAgICAgdHJhbnNmb3JtPSdyb3RhdGUoMCA1MCA1MCkgdHJhbnNsYXRlKDAgLTMwKSc+CiAgICA8L3JlY3Q+CiAgICA8cmVjdCB4PSc0Ni41JyB5PSc0MCcgd2lkdGg9JzcnIGhlaWdodD0nMjAnIHJ4PSc1JyByeT0nNScgZmlsbD0nIzk4OTY5NycKICAgICAgICAgIHRyYW5zZm9ybT0ncm90YXRlKDMwIDUwIDUwKSB0cmFuc2xhdGUoMCAtMzApJz4KICAgICAgICAgICAgICAgICByZXBlYXRDb3VudD0naW5kZWZpbml0ZScvPgogICAgPC9yZWN0PgogICAgPHJlY3QgeD0nNDYuNScgeT0nNDAnIHdpZHRoPSc3JyBoZWlnaHQ9JzIwJyByeD0nNScgcnk9JzUnIGZpbGw9JyM5Qjk5OUEnCiAgICAgICAgICB0cmFuc2Zvcm09J3JvdGF0ZSg2MCA1MCA1MCkgdHJhbnNsYXRlKDAgLTMwKSc+CiAgICAgICAgICAgICAgICAgcmVwZWF0Q291bnQ9J2luZGVmaW5pdGUnLz4KICAgIDwvcmVjdD4KICAgIDxyZWN0IHg9JzQ2LjUnIHk9JzQwJyB3aWR0aD0nNycgaGVpZ2h0PScyMCcgcng9JzUnIHJ5PSc1JyBmaWxsPScjQTNBMUEyJwogICAgICAgICAgdHJhbnNmb3JtPSdyb3RhdGUoOTAgNTAgNTApIHRyYW5zbGF0ZSgwIC0zMCknPgogICAgPC9yZWN0PgogICAgPHJlY3QgeD0nNDYuNScgeT0nNDAnIHdpZHRoPSc3JyBoZWlnaHQ9JzIwJyByeD0nNScgcnk9JzUnIGZpbGw9JyNBQkE5QUEnCiAgICAgICAgICB0cmFuc2Zvcm09J3JvdGF0ZSgxMjAgNTAgNTApIHRyYW5zbGF0ZSgwIC0zMCknPgogICAgPC9yZWN0PgogICAgPHJlY3QgeD0nNDYuNScgeT0nNDAnIHdpZHRoPSc3JyBoZWlnaHQ9JzIwJyByeD0nNScgcnk9JzUnIGZpbGw9JyNCMkIyQjInCiAgICAgICAgICB0cmFuc2Zvcm09J3JvdGF0ZSgxNTAgNTAgNTApIHRyYW5zbGF0ZSgwIC0zMCknPgogICAgPC9yZWN0PgogICAgPHJlY3QgeD0nNDYuNScgeT0nNDAnIHdpZHRoPSc3JyBoZWlnaHQ9JzIwJyByeD0nNScgcnk9JzUnIGZpbGw9JyNCQUI4QjknCiAgICAgICAgICB0cmFuc2Zvcm09J3JvdGF0ZSgxODAgNTAgNTApIHRyYW5zbGF0ZSgwIC0zMCknPgogICAgPC9yZWN0PgogICAgPHJlY3QgeD0nNDYuNScgeT0nNDAnIHdpZHRoPSc3JyBoZWlnaHQ9JzIwJyByeD0nNScgcnk9JzUnIGZpbGw9JyNDMkMwQzEnCiAgICAgICAgICB0cmFuc2Zvcm09J3JvdGF0ZSgyMTAgNTAgNTApIHRyYW5zbGF0ZSgwIC0zMCknPgogICAgPC9yZWN0PgogICAgPHJlY3QgeD0nNDYuNScgeT0nNDAnIHdpZHRoPSc3JyBoZWlnaHQ9JzIwJyByeD0nNScgcnk9JzUnIGZpbGw9JyNDQkNCQ0InCiAgICAgICAgICB0cmFuc2Zvcm09J3JvdGF0ZSgyNDAgNTAgNTApIHRyYW5zbGF0ZSgwIC0zMCknPgogICAgPC9yZWN0PgogICAgPHJlY3QgeD0nNDYuNScgeT0nNDAnIHdpZHRoPSc3JyBoZWlnaHQ9JzIwJyByeD0nNScgcnk9JzUnIGZpbGw9JyNEMkQyRDInCiAgICAgICAgICB0cmFuc2Zvcm09J3JvdGF0ZSgyNzAgNTAgNTApIHRyYW5zbGF0ZSgwIC0zMCknPgogICAgPC9yZWN0PgogICAgPHJlY3QgeD0nNDYuNScgeT0nNDAnIHdpZHRoPSc3JyBoZWlnaHQ9JzIwJyByeD0nNScgcnk9JzUnIGZpbGw9JyNEQURBREEnCiAgICAgICAgICB0cmFuc2Zvcm09J3JvdGF0ZSgzMDAgNTAgNTApIHRyYW5zbGF0ZSgwIC0zMCknPgogICAgPC9yZWN0PgogICAgPHJlY3QgeD0nNDYuNScgeT0nNDAnIHdpZHRoPSc3JyBoZWlnaHQ9JzIwJyByeD0nNScgcnk9JzUnIGZpbGw9JyNFMkUyRTInCiAgICAgICAgICB0cmFuc2Zvcm09J3JvdGF0ZSgzMzAgNTAgNTApIHRyYW5zbGF0ZSgwIC0zMCknPgogICAgPC9yZWN0Pgo8L3N2Zz4=) no-repeat;
      background-size: 100%;
    }
  }
}
</style>
