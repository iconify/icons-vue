<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vr2588d6f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vr2588d6f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:ethernet-port" /></template>
