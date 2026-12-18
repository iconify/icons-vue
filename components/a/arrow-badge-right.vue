<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dfshbqbkd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dfshbqbkd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arrow-badge-right" /></template>
