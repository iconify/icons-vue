<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ot09ccfxx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ot09ccfxx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-square-overlap-2" /></template>
