<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p3df7_hdi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p3df7_hdi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:direct-up-outline" /></template>
