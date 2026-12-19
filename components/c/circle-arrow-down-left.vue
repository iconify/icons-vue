<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fu13sibym.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fu13sibym"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-arrow-down-left" /></template>
