<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pnigqjbjl.css';
import '../../css/r/rwzfq29ln.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pnigqjbjl"/><path class="rwzfq29ln"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:map-pin-duo-stroke" /></template>
