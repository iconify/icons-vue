<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mc-61va2a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mc-61va2a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:switch-circle-to-close" /></template>
