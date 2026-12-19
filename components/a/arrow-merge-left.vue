<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f877v4r2d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f877v4r2d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-merge-left" /></template>
