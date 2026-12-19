<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/scuupbc4y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="scuupbc4y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:cloud-dollar" /></template>
