<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k08cg-bxz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="k08cg-bxz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:netmedic-dark" /></template>
