<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mqtg0zdph.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mqtg0zdph"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:torus" /></template>
