<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lx8-iv8po.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lx8-iv8po"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:traffic-sign-merge-left" /></template>
