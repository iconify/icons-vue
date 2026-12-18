<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pj8txzzge.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pj8txzzge"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arrow-big-right" /></template>
