<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yixa2ybqp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yixa2ybqp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:map-north-filled" /></template>
