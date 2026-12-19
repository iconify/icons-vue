<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/obyje1bbf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="obyje1bbf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:airpod-case-charging" /></template>
