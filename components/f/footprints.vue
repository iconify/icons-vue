<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n-st9t4pd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n-st9t4pd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:footprints" /></template>
