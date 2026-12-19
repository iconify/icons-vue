<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sd153lbkq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sd153lbkq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:filter-simple" /></template>
