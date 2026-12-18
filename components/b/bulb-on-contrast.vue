<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dhdj1qb9o.css';
import '../../css/v/vdbs11b7b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dhdj1qb9o"/><path class="vdbs11b7b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:bulb-on-contrast" /></template>
