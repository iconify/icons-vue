<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/onm6bqb_b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="onm6bqb_b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:record-player" /></template>
