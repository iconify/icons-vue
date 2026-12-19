<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ue3h98bcy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ue3h98bcy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:attachment-diagonal" /></template>
