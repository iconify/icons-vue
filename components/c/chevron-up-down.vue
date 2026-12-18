<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ei6_kob8e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ei6_kob8e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chevron-up-down" /></template>
