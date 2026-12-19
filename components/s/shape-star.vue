<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qrn0-i1hz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qrn0-i1hz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-star" /></template>
