<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qy4pgrrvq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qy4pgrrvq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:navigation-arrow" /></template>
