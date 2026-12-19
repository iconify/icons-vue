<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e5qr_yb1o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e5qr_yb1o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:receipt-line" /></template>
