<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dsmiv3bfk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dsmiv3bfk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:justify-content-center" /></template>
