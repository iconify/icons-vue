<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rnklutb0p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rnklutb0p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-quatrefoil" /></template>
