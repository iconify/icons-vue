<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n7wjs7sel.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n7wjs7sel"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:file-box-solid" /></template>
