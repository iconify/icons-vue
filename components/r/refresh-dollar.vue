<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/plba_mzob.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="plba_mzob"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:refresh-dollar" /></template>
