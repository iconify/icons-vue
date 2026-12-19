<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lrrzjp2se.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lrrzjp2se"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:grid-center-dot" /></template>
