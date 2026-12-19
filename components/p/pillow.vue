<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lcqq06_yc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lcqq06_yc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:pillow" /></template>
