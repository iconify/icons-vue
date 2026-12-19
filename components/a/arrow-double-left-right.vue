<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qrq4sxbss.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qrq4sxbss"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-double-left-right" /></template>
