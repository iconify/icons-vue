<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uabqj4-4z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uabqj4-4z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:laptop-settings" /></template>
