<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kn_hf1pmj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kn_hf1pmj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-octagon" /></template>
