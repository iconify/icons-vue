<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j7fmnlb4r.css';
import '../../css/m/matok5bfi.css';
import '../../css/y/yueyx58jl.css';
import '../../css/w/w7x437b1r.css';
import '../../css/i/ix7k-zhcr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="matok5bfi"/><path class="yueyx58jl"/><path class="w7x437b1r"/><path class="ix7k-zhcr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:diagram-broken" /></template>
