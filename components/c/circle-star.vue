<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qpc1wt8po.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qpc1wt8po"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-star" /></template>
