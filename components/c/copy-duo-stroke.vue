<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jbyletblp.css';
import '../../css/z/zuidq1g3q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jbyletblp"/><path class="zuidq1g3q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:copy-duo-stroke" /></template>
