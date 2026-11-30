<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hzrbdo5uk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hzrbdo5uk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:anthropic-logo" /></template>
