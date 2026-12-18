<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qrsou4eip.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qrsou4eip"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:semaphore" /></template>
