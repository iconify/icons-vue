<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hx-b_wn-z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hx-b_wn-z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-arrow-out-down-right-s" /></template>
