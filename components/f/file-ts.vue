<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wim-3lb9t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wim-3lb9t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-ts" /></template>
