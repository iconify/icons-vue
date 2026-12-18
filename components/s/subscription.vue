<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/v7cgb6bbp.css';
import '../../css/z/z2cmb0bur.css';
import '../../css/y/yz66fib2z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="v7cgb6bbp"/><path class="z2cmb0bur"/><path class="yz66fib2z"/><line x1="12" x2="12" y1="7" y2="8.5"/><line x1="12" x2="12" y1="15.5" y2="17"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:subscription" /></template>
