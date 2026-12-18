<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wwd6_2byq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wwd6_2byq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:hand-writing" /></template>
