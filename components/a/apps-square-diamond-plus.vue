<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aebwf-bbz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aebwf-bbz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:apps-square-diamond-plus" /></template>
