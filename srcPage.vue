<script setup>
</script>

<template>
  <body class="bg-[#161618] bkg5 min-h-screen max-h-auto  overflow-y-hidden">
  <main class="w-full h-screen relative flex justify-center py-20 overflow-y-auto  ">
  
  <div class="flex flex-col absolute justify-center pb-36 w-full px-4  max-w-[50rem]">

  <div class=" bg-gradient-to-b  from-[#1C1C1E] to-[#272729] px-4 py-4 rounded-lg border-[#272729] border-[1.5px]">

    <h2 v-if="dataLoaded" class="flex flex-row mx-auto font-[550] text-[3rem] text-white">${{balance}} </h2>
    <h2 v-if="!dataLoaded" class="flex flex-row  w-[50%] font-[550]  h-[1.5rem] animate-pulse rounded-lg bg-white text-white"><span class="text-[1.5rem] text-[#A8A8A9] mt-7 ml-2"></span></h2>

    <h1 v-if="dataLoaded" class="text-[1rem] font-[450] text-white">[redacted]'s Spending for {{currMonth}} </h1>
    <h1 v-if="!dataLoaded "class="text-[1rem] w-[80%] h-[1.5rem] bg-white animate-pulse font-[450] text-white rounded-lg mt-2 ">[redacted]'s Spending for {{currMonth}} </h1>

  </div>
    <div class="bg-gradient-to-t  from-[#1C1C1E] to-[#272729] px-4 py-4 mt-4 rounded-lg border-[1.5px] border-[#272729]">
      <h3 class=" mt-2 text-white font-[550]">[redacted]'s Transactions:</h3>
      <div class="mt-4">
      <div class="mt-3" v-if="!dataLoaded">
        <div class="py-3 w-full border-[1.5px] border-[#404045] drop-shadow-md bg-[#252528] rounded-lg hover:scale-[1.02] transition duration-100 ">
      
      <div class="flex flex-row w-full justify-between px-4 ">


<div class="flex flex-row gap-x-2">
<div class="w-7 h-7 bg-[#BDBDBD] rounded-md animate-pulse text-[#BDBDBD]">

      </div>
      <p class="my-auto text-[#BDBDBD] animate-pulse rounded-md bg-[#BDBDBD]">Merchant Example</p>
    </div>
      <p class="my-auto text-[#BDBDBD] animate-pulse rounded-md bg-[#BDBDBD]">$4.00</p>
      
      </div>
    </div>
      
    <div class="py-3 w-full border-[1.5px] border-[#404045] drop-shadow-md bg-[#252528] mt-2 rounded-lg hover:scale-[1.02] transition duration-100 ">
      
      <div class="flex flex-row w-full justify-between px-4 ">


<div class="flex flex-row gap-x-2">
<div class="w-7 h-7 bg-[#BDBDBD] rounded-md animate-pulse text-[#BDBDBD]">

      </div>
      <p class="my-auto text-[#BDBDBD] animate-pulse rounded-md bg-[#BDBDBD]">Merchant Example</p>
    </div>
      <p class="my-auto text-[#BDBDBD] animate-pulse rounded-md bg-[#BDBDBD]">$4.00</p>
      
      </div>
    </div>

    <div class="py-3 w-full border-[1.5px] border-[#404045] mt-2  drop-shadow-md bg-[#252528] rounded-lg hover:scale-[1.02] transition duration-100 ">
      
      <div class="flex flex-row w-full justify-between px-4 ">


<div class="flex flex-row gap-x-2">
<div class="w-7 h-7 bg-[#BDBDBD] rounded-md animate-pulse text-[#BDBDBD]">

      </div>
      <p class="my-auto text-[#BDBDBD] animate-pulse rounded-md bg-[#BDBDBD]">Merchant Example</p>
    </div>
      <p class="my-auto text-[#BDBDBD] animate-pulse rounded-md bg-[#BDBDBD]">$4.00</p>
      
      </div>
    </div>
      
      </div>
    <div class="mt-3 " v-if="dataLoaded" v-for="transaction in transactions">
  
      <div class="py-3 w-full border-[1.5px] border-[#404045] drop-shadow-md bg-[#252528] rounded-lg hover:scale-[1.02] cursor-pointer  box transition duration-100 ">
      
        <div class="flex flex-row w-full justify-between px-4 ">


<div class="flex flex-row gap-x-2">
<div class="w-10 h-10 bg-black rounded-xl text-[#BDBDBD]">
          <img class="rounded-lg" :src="transaction.Image"> 
        </div>
        <p class="my-auto text-[#BDBDBD]">{{transaction.Merchant}}</p>
      </div>
        <p class="my-auto text-[#BDBDBD]">${{transaction.Amount.toFixed(2)}}</p>
        
        </div>
      </div>
    </div>
  </div>
  </div>



  <div class="bg-gradient-to-t  from-[#1C1C1E] to-[#272729] px-4 py-4 mt-4 rounded-lg border-[1.5px] border-[#272729]">
      <h3 class=" mt-2 text-white font-[550]">[redacted]'s Largest Transaction in {{currMonth}}:</h3>
      <div class="mt-4">
      <div class="mt-3" v-if="!dataLoaded">

    

    <div class="py-3 w-full border-[1.5px] border-[#404045] mt-2  drop-shadow-md bg-[#252528] rounded-lg hover:scale-[1.02] transition duration-100 ">
      
      <div class="flex flex-row w-full justify-between px-4 ">


<div class="flex flex-row gap-x-2">
<div class="w-7 h-7 bg-[#BDBDBD] rounded-md animate-pulse text-[#BDBDBD]">

      </div>
      <p class="my-auto text-[#BDBDBD] animate-pulse rounded-md bg-[#BDBDBD]">Merchant Example</p>
    </div>
      <p class="my-auto text-[#BDBDBD] animate-pulse rounded-md bg-[#BDBDBD]">$4.00</p>
      
      </div>
    </div>
      
      </div>
    <div class="mt-3 " v-if="dataLoaded" >
  
      <div class="py-3 w-full border-[1.5px] border-[#404045] drop-shadow-md bg-[#252528] rounded-lg hover:scale-[1.02] cursor-pointer  box transition duration-100 ">
      
        <div class="flex flex-row w-full justify-between px-4 ">


<div class="flex flex-row gap-x-2">
<div class="w-10 h-10 bg-black rounded-xl text-[#BDBDBD]">
          <img class="rounded-lg" :src="bigTransactions.Image"> 
        </div>
        <p class="my-auto text-[#BDBDBD]">{{bigTransactions.Merchant}}</p>
      </div>
        <p class="my-auto text-[#BDBDBD]">${{bigTransactions.Amount.toFixed(2)}}</p>
        
        </div>
      </div>
    </div>
  </div>
  </div>





  <div class="bg-gradient-to-t  from-[#1C1C1E] to-[#272729] px-4 py-4 mt-4 rounded-lg border-[1.5px] border-[#272729]">


      <h2 v-if="dataLoaded" class="flex flex-row mx-auto font-[550] text-[3rem] text-white">${{(balance*(1+0.2049) - balance).toFixed(2)}}  </h2>
    <h2 v-if="!dataLoaded" class="flex flex-row  w-[50%] font-[550]  h-[1.5rem] animate-pulse rounded-lg bg-white text-white"><span class="text-[1.5rem] text-[#A8A8A9] mt-7 ml-2"></span></h2>

    <h1 v-if="dataLoaded" class="text-[1rem] font-[450] text-white">Could have been earned if spendings were invested in S&P 500</h1>
    <h1 v-if="!dataLoaded "class="text-[1rem] w-[80%] h-[1.5rem] bg-white animate-pulse font-[450] text-white rounded-lg mt-2 ">Potential Money Earned</h1>
  </div>


  <div class="bg-gradient-to-t  from-[#1C1C1E] to-[#272729] px-4 py-4 mt-4 rounded-lg border-[1.5px] border-[#272729]">


<h2 v-if="dataLoaded" class="flex flex-row mx-auto font-[550] text-[3rem] text-white">{{(balance/goal)*100}}% <span class="text-[1rem] text-[#A8A8A9] mt-9 ml-2">({{balance}}/{{goal}})</span> </h2>
<h2 v-if="!dataLoaded" class="flex flex-row  w-[50%] font-[550]  h-[1.5rem] animate-pulse rounded-lg bg-white text-white"><span class="text-[1.5rem] text-[#A8A8A9] mt-7 ml-2"></span></h2>

<h1 v-if="dataLoaded" class="text-[1rem] font-[450] text-white">Of the monthly budget has already been spent</h1>
<h1 v-if="!dataLoaded "class="text-[1rem] w-[80%] h-[1.5rem] bg-white animate-pulse font-[450] text-white rounded-lg mt-2 ">Potential Money Earned</h1>
</div>


  </div>


  
  </main>
  </body>
</template>


<style scoped>

.bkg5 {
  background-color: #161618;
background-image: url("data:image/svg+xml,%3Csvg width='80' height='80' viewBox='0 0 80 80' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23454545' fill-opacity='0.31'%3E%3Cpath d='M50 50c0-5.523 4.477-10 10-10s10 4.477 10 10-4.477 10-10 10c0 5.523-4.477 10-10 10s-10-4.477-10-10 4.477-10 10-10zM10 10c0-5.523 4.477-10 10-10s10 4.477 10 10-4.477 10-10 10c0 5.523-4.477 10-10 10S0 25.523 0 20s4.477-10 10-10zm10 8c4.418 0 8-3.582 8-8s-3.582-8-8-8-8 3.582-8 8 3.582 8 8 8zm40 40c4.418 0 8-3.582 8-8s-3.582-8-8-8-8 3.582-8 8 3.582 8 8 8z' /%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
}

.box:hover {

  border: 1.5px solid #0000;

  background: linear-gradient(black, black) padding-box, linear-gradient(
        var(--angle),
        #8c0099
,
        #D2CFCF
      ) border-box;
  animation: 3s rotate linear infinite;
}



@keyframes rotate {
  to {
    --angle: 360deg;
  }
}

@property --angle {
  syntax: "<angle>";
  initial-value: 0deg;
  inherits: false;
}
 

</style>

<script setup>

import { doc, getDoc, getFirestore} from "firebase/firestore";
import {ref} from 'vue';

const db = getFirestore();
const transactions = ref({});
const bigTransactions = ref();
const balance = ref(0);
const docRef = doc(db, "users", "[redacted]");
var months = ['January', 'February', 'March', 'April', 'May', 'June', 'July', 'August', 'September', 'October', 'November', 'December'];;
var date = new Date();
const goal = ref(0)
const currMonth = ref(months[date.getMonth()] + ' ' + date.getFullYear());
const dataLoaded = ref(false);

const getData = async () => { 

const docSnap = await getDoc(docRef);
if (docSnap.exists()) {
  console.log("Document data:", docSnap.data());

  transactions.value = docSnap.data()['transactions'];
  goal.value = docSnap.data()['goal'].toFixed(2)
  


} else {
  console.log("No such document!");
}

bigTransactions.value = transactions.value['1'];
for (const keyVal in transactions.value) {
    balance.value = balance.value + transactions.value[keyVal]['Amount'];
    if (transactions.value[keyVal]['Amount'] > bigTransactions.value['Amount']) {
      bigTransactions.value = transactions.value[keyVal];
    }
  
} 
balance.value = balance.value.toFixed(2)
dataLoaded.value = true;
console.log(dataLoaded.value);
}

getData();



</script>