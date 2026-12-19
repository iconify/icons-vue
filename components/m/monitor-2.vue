<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nl994qbcv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nl994qbcv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:monitor-2" /></template>
