<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aawzj5ahm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aawzj5ahm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-nested-bottom-right" /></template>
