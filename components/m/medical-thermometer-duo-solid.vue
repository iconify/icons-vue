<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u6yu1gbby.css';
import '../../css/r/r24s71b5t.css';
import '../../css/r/r7bi4zbei.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u6yu1gbby"/><path class="r24s71b5t"/><path class="r7bi4zbei"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:medical-thermometer-duo-solid" /></template>
