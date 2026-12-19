<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pq_0x8tvx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pq_0x8tvx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-rhombus-horiz" /></template>
