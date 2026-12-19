<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/osoix_bmo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="osoix_bmo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-circle-chart" /></template>
