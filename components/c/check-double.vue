<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i38uhdb0v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i38uhdb0v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:check-double" /></template>
