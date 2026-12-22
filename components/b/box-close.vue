<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pmw2xocqp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pmw2xocqp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:box-close" /></template>
