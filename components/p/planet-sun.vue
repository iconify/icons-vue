<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/br4rewjkh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="br4rewjkh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:planet-sun" /></template>
