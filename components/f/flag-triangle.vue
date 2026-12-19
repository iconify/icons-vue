<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uxy233m7v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uxy233m7v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:flag-triangle" /></template>
