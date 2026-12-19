<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rp-zw1bdq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rp-zw1bdq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-up" /></template>
