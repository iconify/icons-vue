<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ooy74jdeu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="ooy74jdeu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:cattle-grid-top" /></template>
