<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/ti_9i7bjn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="primary ti_9i7bjn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:xbox-duotone" /></template>
