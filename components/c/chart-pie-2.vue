<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pwyq4u11y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pwyq4u11y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-pie-2" /></template>
