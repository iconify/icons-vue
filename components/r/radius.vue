<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nwe9vrbfx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nwe9vrbfx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:radius" /></template>
