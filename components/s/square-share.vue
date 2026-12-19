<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r01chzubp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r01chzubp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-share" /></template>
