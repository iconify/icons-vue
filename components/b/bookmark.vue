<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jzl4icbbh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jzl4icbbh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bookmark" /></template>
