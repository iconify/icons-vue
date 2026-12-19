<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/naqp7sb5b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="naqp7sb5b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-settings" /></template>
