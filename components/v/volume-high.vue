<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aec4e79ua.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aec4e79ua"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:volume-high" /></template>
