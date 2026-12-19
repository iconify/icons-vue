<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xvd0d6b2c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xvd0d6b2c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:line-style" /></template>
