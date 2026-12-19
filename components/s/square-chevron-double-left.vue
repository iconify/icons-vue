<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qv4jbhb1v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qv4jbhb1v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-chevron-double-left" /></template>
