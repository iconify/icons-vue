<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lz1fcy_vb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lz1fcy_vb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:globe-stand" /></template>
