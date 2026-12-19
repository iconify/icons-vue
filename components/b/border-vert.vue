<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cxoyq10cl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cxoyq10cl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:border-vert" /></template>
