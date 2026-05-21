<script>

</script>
<template>
    <nav class="w-full fixed z-50 backdrop-blur-lg bg-white/20">
        <div class="lg:flex lg:justify-around items-center md:flex md:justify-around sm:flex sm:justify-center sm:gap-10 flex justify-center">
            <div class="flex items-center">
                <img class="w-30 h-20" src="../assets/image/wellnesslogo.png" alt="">
                <h1 class="font-black text-white sm:text-2xl text-2xl mr-10 lg:flex md:flex sm:flex hidden">BETTERYOU</h1>
            </div>
            <div class="gap-5 text-lg font-semibold text-white md:text-base lg:flex md:hidden sm:hidden hidden">
                <button class="cursor-pointer hover:scale-underline">HOME</button>
                <button class="cursor-pointer hover:scale-underline">PAGES</button>
                <button class="cursor-pointer hover:scale-underline">COURES</button>
                <button class="cursor-pointer hover:scale-underline">EVENTS</button>
                <button class="cursor-pointer hover:scale-underline">PORTFOLIO</button>
                <button class="cursor-pointer hover:scale-underline">BLOG</button>
                <button class="cursor-pointer hover:scale-underline">ELEMENTS</button>
            </div>
            <div class="flex items-center gap-2">
                <svg class="w-6 h-6 text-gray-800 dark:text-white" aria-hidden="true" xmlns="http://www.w3.org/2000/svg"
                    width="24" height="24" fill="none" viewBox="0 0 24 24">
                    <path stroke="currentColor" stroke-linecap="round" stroke-width="2"
                        d="m21 21-3.5-3.5M17 10a7 7 0 1 1-14 0 7 7 0 0 1 14 0Z" />
                </svg>
                <button
                    class="px-5 py-2 bg-green-400 text-white cursor-pointer hover:scale-105 font-semibold text-lg rounded lg:flex md:hidden sm:hidden hidden">FREE
                    QUOTE</button>
                <div class="lg:hidden md:flex sm:flex flex px-3 py-2 bg-green-400 mr-10">
                    <svg class="w-6 h-6 text-gray-800 dark:text-white font-bold" aria-hidden="true"
                        xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24">
                        <path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                            d="M18 6H6m12 4H6m12 4H6m12 4H6" />
                    </svg>
                </div>
            </div>
        </div>
    </nav>
</template>