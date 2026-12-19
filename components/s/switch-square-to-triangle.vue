<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o06kbacmd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o06kbacmd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:switch-square-to-triangle" /></template>
