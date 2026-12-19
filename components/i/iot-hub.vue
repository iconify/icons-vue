<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jqhg5ob7j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jqhg5ob7j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:iot-hub" /></template>
