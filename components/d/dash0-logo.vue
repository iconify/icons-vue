<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oqgnvoe-g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oqgnvoe-g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:dash0-logo" /></template>
