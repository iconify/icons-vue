<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qrseo_bhx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qrseo_bhx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:pc-tower" /></template>
