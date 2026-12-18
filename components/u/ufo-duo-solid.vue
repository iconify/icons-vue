<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cvtn8ydmh.css';
import '../../css/w/wqly6jl3c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cvtn8ydmh"/><path class="wqly6jl3c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:ufo-duo-solid" /></template>
