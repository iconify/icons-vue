<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dlxx5rbag.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dlxx5rbag"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:design" /></template>
