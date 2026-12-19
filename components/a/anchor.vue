<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/na7cur-vf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="na7cur-vf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:anchor" /></template>
