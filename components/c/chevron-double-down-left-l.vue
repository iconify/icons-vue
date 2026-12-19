<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dkt20p7ex.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dkt20p7ex"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-double-down-left-l" /></template>
