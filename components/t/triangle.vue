<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/on4yirbll.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="on4yirbll"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:triangle" /></template>
