<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qbjn9bb7t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qbjn9bb7t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:hanger" /></template>
