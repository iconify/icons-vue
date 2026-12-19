<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qj56ynexq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qj56ynexq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:cloud-plus" /></template>
