<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k1o2_3b1r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k1o2_3b1r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:sd-card-play" /></template>
