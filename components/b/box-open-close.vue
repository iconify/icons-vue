<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ne9audblm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ne9audblm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:box-open-close" /></template>
