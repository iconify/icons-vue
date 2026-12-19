<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qn2qam6pi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qn2qam6pi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-double-down-l" /></template>
