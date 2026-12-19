<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ajukr-bfb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ajukr-bfb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:node-management-2" /></template>
