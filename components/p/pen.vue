<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s60pa07lv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s60pa07lv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:pen" /></template>
