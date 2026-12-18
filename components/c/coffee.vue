<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n0en3qb3e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n0en3qb3e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:coffee" /></template>
