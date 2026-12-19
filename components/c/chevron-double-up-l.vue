<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vku6uw8xj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vku6uw8xj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-double-up-l" /></template>
