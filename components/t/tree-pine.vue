<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ofxpv8bhz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ofxpv8bhz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:tree-pine" /></template>
