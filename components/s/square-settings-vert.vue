<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xsgxk4fwa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xsgxk4fwa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-settings-vert" /></template>
