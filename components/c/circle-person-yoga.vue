<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u5jl20bee.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u5jl20bee"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-person-yoga" /></template>
