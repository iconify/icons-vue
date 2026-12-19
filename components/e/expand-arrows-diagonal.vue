<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l3_ovw3qh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l3_ovw3qh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:expand-arrows-diagonal" /></template>
