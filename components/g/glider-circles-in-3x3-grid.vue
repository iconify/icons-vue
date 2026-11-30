<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tcuzmwbzy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="tcuzmwbzy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:glider-circles-in-3x3-grid" /></template>
