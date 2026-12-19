<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/exz_k-bmt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="exz_k-bmt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrow-left-2-outline" /></template>
