<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ynj-bepyu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ynj-bepyu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrange-circle-bold" /></template>
