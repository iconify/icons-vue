<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iyl_3hc9e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iyl_3hc9e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-grouped-column-no-axes" /></template>
