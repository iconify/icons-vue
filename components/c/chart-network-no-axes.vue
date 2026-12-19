<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cen-2-bvu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cen-2-bvu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-network-no-axes" /></template>
