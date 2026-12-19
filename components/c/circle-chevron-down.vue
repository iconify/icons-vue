<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x6m358v_q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x6m358v_q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-chevron-down" /></template>
