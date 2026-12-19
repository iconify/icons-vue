<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yu05onb1g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yu05onb1g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:messages-circle" /></template>
