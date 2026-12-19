<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dsc93vmgp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dsc93vmgp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:apps-square-circle-arrow-horiz" /></template>
