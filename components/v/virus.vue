<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f-g_ddb9x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f-g_ddb9x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:virus" /></template>
