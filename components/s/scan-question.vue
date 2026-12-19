<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gdep63bvb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gdep63bvb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:scan-question" /></template>
