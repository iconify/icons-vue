<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sxgg1tblw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sxgg1tblw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:monitor-3-dots" /></template>
