<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rr62cmhnm.css';
import '../../css/q/q1t387b8a.css';
import '../../css/o/o-rztwbcn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rr62cmhnm"/><path class="q1t387b8a"/><path class="o-rztwbcn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:instagram-duo-solid" /></template>
