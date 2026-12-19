<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/umgan3b-p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="umgan3b-p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:earth-arrow-down" /></template>
