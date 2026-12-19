<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qz9cvkb8x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qz9cvkb8x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-percentage-column-no-axes" /></template>
