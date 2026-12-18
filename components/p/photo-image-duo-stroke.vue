<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f5f-wu56g.css';
import '../../css/n/nhkuhvizk.css';
import '../../css/e/etugpiv_o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f5f-wu56g"/><path class="nhkuhvizk"/><path class="etugpiv_o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:photo-image-duo-stroke" /></template>
