<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jl59e1bdw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jl59e1bdw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-plus-s" /></template>
