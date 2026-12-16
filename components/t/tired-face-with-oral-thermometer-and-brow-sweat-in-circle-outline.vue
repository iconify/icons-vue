<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eff023u0o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="eff023u0o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:tired-face-with-oral-thermometer-and-brow-sweat-in-circle-outline" /></template>
