<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wvs6eqbjl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wvs6eqbjl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-dashed-star" /></template>
