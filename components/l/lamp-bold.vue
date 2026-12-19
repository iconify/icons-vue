<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jl01y6g4h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jl01y6g4h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:lamp-bold" /></template>
