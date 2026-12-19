<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xphgo-bsx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xphgo-bsx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-nested-bottom-left" /></template>
