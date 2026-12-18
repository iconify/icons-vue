<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nws95h-sm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nws95h-sm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:fertility" /></template>
