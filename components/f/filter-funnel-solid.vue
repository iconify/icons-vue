<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/ssq97mw1h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ssq97mw1h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:filter-funnel-solid" /></template>
