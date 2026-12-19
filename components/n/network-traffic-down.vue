<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ifpt6wnrx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ifpt6wnrx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:network-traffic-down" /></template>
