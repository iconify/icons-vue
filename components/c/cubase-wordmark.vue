<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hzc9_o1rh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="hzc9_o1rh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:cubase-wordmark" /></template>
