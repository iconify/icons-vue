<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qbybipthi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qbybipthi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:brackets-angle-back-slash" /></template>
