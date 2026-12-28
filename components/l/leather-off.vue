<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mohw34bhv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mohw34bhv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:leather-off" /></template>
